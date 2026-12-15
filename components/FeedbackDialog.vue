<template>
    <!-- eager keeps the Turnstile container mounted between opens; the dialog is only marked modal while open. -->
    <v-dialog v-model="dialogOpen" max-width="560" scrollable eager :aria-labelledby="titleId"
              :aria-modal="dialogOpen ? 'true' : undefined" @after-leave="clearReceipt">
        <template #activator="{ props: activatorProps }">
            <a v-bind="activatorProps" :href="fallbackUrl" target="_blank" rel="noopener" @click.prevent>
                Give Feedback
                <v-icon icon="mdi-message-outline"/>
            </a>
        </template>

        <form @submit.prevent="send">
            <v-card>
                <v-card-item>
                    <v-card-title :id="titleId">{{ text?.title ?? 'Send feedback' }}</v-card-title>
                    <template #append>
                        <v-btn icon="mdi-close" variant="text" :aria-label="text?.close ?? 'Close'"
                               @click="dialogOpen = false"/>
                    </template>
                </v-card-item>

                <v-card-text>
                    <div v-if="loading || (!form && !loadFailed)" class="d-flex align-center ga-3" role="status">
                        <v-progress-circular indeterminate color="primary" aria-hidden="true"/>
                        {{ text?.loading ?? 'Loading form…' }}
                    </div>
                    <div v-else-if="referenceId && text" role="status">
                        <p>{{ text.success }}</p>
                        <p class="mt-2">{{ text.reference }}: <code>{{ referenceId }}</code></p>
                        <p v-if="copyFailed" class="mt-2">Couldn’t copy the reference. Select it to copy it manually.</p>
                    </div>
                    <template v-else-if="form && text">
                        <div class="text-subtitle-2">{{ text.categoryLegend }}</div>
                        <v-chip-group :model-value="draft.category" mandatory filter color="primary"
                                      :disabled="sending" :aria-label="text.categoryLegend" role="group"
                                      @update:model-value="selectCategory">
                            <v-chip v-for="category in form.categories" :key="category.id" :value="category.id"
                                    role="button" :aria-pressed="draft.category === category.id">
                                {{ categoryLabel(category) }}
                            </v-chip>
                        </v-chip-group>

                        <div v-if="ratingKind" class="mb-4">
                            <div class="text-subtitle-2 mb-1">{{ ratingLabel }}</div>
                            <v-btn-toggle v-if="ratingKind === 'thumbs'" :model-value="draft.rating?.value"
                                          :disabled="sending" color="primary" variant="outlined"
                                          :aria-label="ratingLabel" role="group"
                                          @update:model-value="setThumbs">
                                <v-btn value="up" icon="mdi-thumb-up-outline" :aria-label="text.thumbsUp"
                                       :aria-pressed="draft.rating?.value === 'up'"/>
                                <v-btn value="down" icon="mdi-thumb-down-outline" :aria-label="text.thumbsDown"
                                       :aria-pressed="draft.rating?.value === 'down'"/>
                            </v-btn-toggle>
                            <v-rating v-else :model-value="draft.rating?.value ?? 0"
                                      clearable :disabled="sending" color="primary"
                                      :aria-label="ratingLabel"
                                      :item-aria-label="text.star.replace('{n}', '{0}')"
                                      @update:model-value="setStars"/>
                        </div>

                        <v-textarea ref="messageInput" v-model="draft.message" counter="2000" maxlength="2000"
                                    rows="4" :label="requiresText ? text.message : text.messageOptional"
                                    :disabled="sending"/>
                        <v-text-field v-if="form.contact" v-model="draft.contact" type="email" maxlength="254"
                                      :label="text.contact" :hint="text.contactHint" persistent-hint
                                      :disabled="sending"/>

                        <div v-if="form.systemInfo?.categories.includes(draft.category)" class="mb-3">
                            <v-checkbox :model-value="draft.includeSystem ?? false" :label="text.system"
                                        :disabled="sending" hide-details @update:model-value="setIncludeSystem"/>
                            <v-btn size="small" variant="text" :disabled="sending" :aria-expanded="showSystemInfo"
                                   :append-icon="showSystemInfo ? 'mdi-chevron-up' : 'mdi-chevron-down'"
                                   @click="toggleSystemInfo">
                                {{ text.systemPreview }}
                            </v-btn>
                            <ul v-if="showSystemInfo && draft.system" class="ml-6 mt-1 text-caption">
                                <li v-for="(value, key) in draft.system" :key="key">
                                    {{ key }}: {{ typeof value === 'object' ? `${value.width} × ${value.height}` : value }}
                                </li>
                            </ul>
                        </div>

                        <p class="text-caption text-medium-emphasis">
                            {{ text.privacy }}
                            <a href="https://legal.inventivetalent.org/privacy" target="_blank" rel="noopener">
                                {{ text.privacyLink }}
                            </a>
                        </p>
                    </template>

                    <div v-show="form && !referenceId" ref="challenge"/>
                    <v-alert v-show="errorMessage" class="mt-3" type="error" variant="tonal" aria-live="polite">
                        {{ errorMessage }}
                    </v-alert>
                </v-card-text>

                <v-card-actions v-if="loadFailed">
                    <v-btn :href="fallbackUrl" target="_blank" rel="noopener">Open Google Form</v-btn>
                    <v-btn ref="retryButton" color="primary" variant="flat" @click="loadForm()">{{ text?.retry ?? 'Retry' }}</v-btn>
                </v-card-actions>
                <v-card-actions v-else-if="referenceId && text">
                    <v-btn @click="copyReference">{{ copied ? text.copied : text.copy }}</v-btn>
                    <v-btn ref="doneButton" color="primary" variant="flat" @click="dialogOpen = false">
                        {{ text.done }}
                    </v-btn>
                </v-card-actions>
                <v-card-actions v-else-if="form && text">
                    <v-btn v-if="errorCode === 'verification_unavailable'" :href="fallbackUrl" target="_blank"
                           rel="noopener">Open Google Form</v-btn>
                    <v-btn ref="sendButton" type="submit" color="primary" variant="flat"
                           :loading="sending" :disabled="sending">
                        {{ sending ? text.sending : text.send }}
                    </v-btn>
                    <!-- Hidden next to the fallback button: all three don't fit on a phone. -->
                    <template v-if="errorCode !== 'verification_unavailable'">
                        <v-spacer/>
                        <a href="https://tellbox.dev" target="_blank" rel="noopener"
                           class="text-caption text-medium-emphasis text-decoration-none text-end me-2">Powered by tellbox</a>
                    </template>
                </v-card-actions>
            </v-card>
        </form>
    </v-dialog>
</template>
<script setup lang="ts">
import type { Draft, PublicForm, Session } from '@tellbox/core';

const props = defineProps<{
    version: string,
    path: string[]
}>();

const fallbackUrl = 'https://forms.gle/1P7vMomYP16zC5ix5';
const { feedback } = useRuntimeConfig().public;
const titleId = useId();
const dialogOpen = ref(false);
const core = shallowRef<typeof import('@tellbox/core')>();
const form = shallowRef<PublicForm>();
const draft = ref<Draft>({ category: '' });
const loading = ref(false);
const loadFailed = ref(false);
const sending = ref(false);
const errorCode = ref<string>();
const referenceId = ref<string>();
const copied = ref(false);
const copyFailed = ref(false);
const showSystemInfo = ref(false);
const challenge = ref<HTMLElement>();
const messageInput = ref<{ focus: () => void }>();
const sendButton = ref<{ $el: HTMLButtonElement }>();
const doneButton = ref<{ $el: HTMLButtonElement }>();
const retryButton = ref<{ $el: HTMLButtonElement }>();

let session: Session | undefined;
let disposed = false;
let reloadOnRetry = false;
let closingReceipt: string | undefined;

const text = computed(() => core.value?.strings.en);
const requiresText = computed(() => form.value?.categories.find(category => category.id === draft.value.category)?.requiresText);
const ratingKind = computed(() => {
    const rating = form.value?.rating;
    return rating?.categories.includes(draft.value.category) ? rating.kind : undefined;
});
// On a bug report the rating is about the site as a whole, not the bug.
const ratingLabel = computed(() => draft.value.category === 'bug' ? 'Overall rating' : text.value?.ratingLegend);
const errorMessage = computed(() => {
    if (loadFailed.value) return text.value?.loadFailed ?? 'The feedback form couldn’t load.';
    const errors = text.value?.errors;
    const code = errorCode.value;
    if (form.value && errors && code) return Object.hasOwn(errors, code) ? errors[code] : errors.generic;
});

watch(dialogOpen, open => {
    if (!open) closingReceipt = referenceId.value;
    else if (import.meta.client && !form.value) void loadForm();
});

onBeforeUnmount(() => {
    disposed = true;
    session?.destroy();
});

function clearReceipt() {
    // A send that finishes while the dialog is closing keeps its receipt for the next open.
    if (dialogOpen.value || referenceId.value !== closingReceipt) return;
    referenceId.value = undefined;
    copied.value = false;
    copyFailed.value = false;
}

async function loadForm(reload = reloadOnRetry) {
    if (loading.value || !import.meta.client) return;
    loading.value = true;
    loadFailed.value = false;
    reloadOnRetry = reload;
    form.value = undefined;

    try {
        const api = core.value ?? await import('@tellbox/core');
        if (disposed) return;
        core.value = api;
        session ??= api.createSession({
            endpoint: feedback.endpoint,
            site: feedback.site,
            lang: 'en',
            theme: 'dark',
            onVerificationError: () => {
                if (!disposed && form.value && !referenceId.value) errorCode.value = 'verification_failed';
            }
        });
        const config = await session.form({ reload });
        if (disposed) return;
        draft.value = api.applyCategory(config, draft.value, draft.value.category);
        if (!config.contact) delete draft.value.contact;
        form.value = config;
        errorCode.value = reload ? 'form_changed' : undefined;
    } catch {
        if (!disposed) loadFailed.value = true;
        return;
    } finally {
        loading.value = false;
    }

    // Keep the challenge container mounted when Vuetify hides the dialog so retries reuse the session.
    await nextTick();
    if (disposed || !challenge.value) return;
    void session.mountChallenge(challenge.value).catch(() => {
        if (!disposed) errorCode.value = 'verification_unavailable';
    });
}

function categoryLabel({ id, label }: PublicForm['categories'][number]) {
    const categories = text.value?.categories;
    return label?.en ?? (categories && Object.hasOwn(categories, id) ? categories[id] : id);
}

function selectCategory(category: string) {
    if (!form.value || !core.value) return;
    draft.value = core.value.applyCategory(form.value, draft.value, category);
    showSystemInfo.value = false;
    errorCode.value = undefined;
}

function setThumbs(value: 'up' | 'down' | undefined) {
    draft.value.rating = value ? { kind: 'thumbs', value } : undefined;
}

function setStars(value: string | number) {
    const star = ([1, 2, 3, 4, 5] as const).find(star => star === value);
    draft.value.rating = star ? { kind: 'stars', value: star } : undefined;
}

function setIncludeSystem(included: boolean | null) {
    draft.value.includeSystem = !!included;
    if (included) draft.value.system ??= core.value?.collectSystemInfo();
}

function toggleSystemInfo() {
    showSystemInfo.value = !showSystemInfo.value;
    if (showSystemInfo.value) draft.value.system ??= core.value?.collectSystemInfo();
}

async function send() {
    const api = core.value;
    if (!form.value || !api || !session || sending.value || referenceId.value) return;
    const problem = api.checkDraft(form.value, draft.value);
    if (problem) {
        errorCode.value = problem;
        messageInput.value?.focus();
        return;
    }

    sending.value = true;
    errorCode.value = undefined;
    let readingContext = false;
    try {
        const { id } = await session.submit(draft.value, {
            context: () => {
                readingContext = true;
                const context = { version: props.version, path: props.path.join('/') };
                readingContext = false;
                return context;
            }
        });
        if (disposed) return;
        draft.value = api.applyCategory(form.value, { category: '' });
        showSystemInfo.value = false;
        errorCode.value = undefined;
        referenceId.value = id;
        await nextTick();
        if (dialogOpen.value) doneButton.value?.$el.focus();
    } catch (error) {
        if (disposed) return;
        const code = !readingContext && error instanceof api.TellboxError ? error.code : 'generic';
        if (code === 'form_changed') await loadForm(true);
        else errorCode.value = code;
    } finally {
        sending.value = false;
        await nextTick();
        if (dialogOpen.value && document.activeElement === document.body) {
            (sendButton.value ?? retryButton.value)?.$el.focus();
        }
    }
}

async function copyReference() {
    const id = referenceId.value;
    if (!id) return;
    try {
        await navigator.clipboard.writeText(id);
        if (referenceId.value !== id) return;
        copied.value = true;
        copyFailed.value = false;
    } catch {
        if (referenceId.value === id) copyFailed.value = true;
    }
}
</script>
