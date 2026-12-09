<template>
    <section
        :class="[
            'vs-module-wrapper',
            `vs-module-wrapper--${module.themeValue || 'light'}`,
            'text-start',
            module.nested ? 'py-0 mt-n500' : 'py-0',
        ]"
    >
        <VsArticle
            :title="module.title"
            :anchor-link="module.anchor ? formatLink(module.anchor) : ''"
            business-support
            :heading-level="module.nested ? 3 : 2"
            :heading-style="module.nested ? 'heading-m' : 'heading-xl'"
        >
            <template
                v-if="module.introduction && module.introduction.value"
                #vs-article-intro
            >
                <div v-html="module.introduction.value" />
            </template>

            <template
                v-if="module.image || module.video"
                #vs-article-img
            >
                <VsBrMedia
                    v-if="module.image"
                    :image="module.image.cmsImage"
                    :image-description="module.image.description"
                />

                <VsVideo
                    :cookies-loaded="cookiesLoaded"
                    :cookies-allowed="cookiesAllowed"
                    v-if="module.video"
                    :video-title="module.video.label"
                    :video-id="module.video.youtubeId
                        ? module.video.youtubeId
                        : extractYoutubeId(module.video.url)
                    "
                    :locale="configStore.locale"
                    :single-minute-descriptor="configStore.getLabel('video', 'video.minute-text')"
                    :plural-minute-descriptor="configStore.getLabel('video', 'video.minutes-text')"
                    :no-cookies-message="configStore.getLabel('video', 'video.no-cookies')"
                    :no-js-message="configStore.getLabel('video', 'video.no-js')"
                    :cookie-btn-text="configStore.getLabel('essentials.global', 'cookie.link-message')"
                    :error-message="configStore.getLabel('essentials.global', 'third-party-error')"
                />
            </template>

            <VsArticleSection
                v-for="(section, index) in articleSections"
                :key="index"
                sidebar-align="right"
                business-support
            >
                <template
                    #article-sidebar
                    v-if="section.video || section.quote || section.image"
                >
                    <VsBrArticleSidebar
                        :section="section"
                        alignment="right"
                    />
                </template>

                <template v-if="section.copy">
                    <VsBrRichText :input-content="section.copy.value" />
                </template>

                <VsBrDownloadCard
                    v-if="section.link"
                    :link="section.link"
                    :within-nested="module.nested || null"
                />
            </VsArticleSection>
        </VsArticle>
    </section>
</template>

<script lang="ts" setup>
import useVerifyCookies from '~/composables/useVerifyCookies.ts';
import cookieValues from '~/utls/required-cookies-data.ts';
import {
    VsArticle,
    VsArticleSection,
    VsVideo,
} from '@visitscotland/component-library/components';

import formatLink from '~/composables/formatLink.ts';

import VsBrDownloadCard from '~/components/Modules/VsBrDownloadCard.vue';
import VsBrMedia from '~/components/Modules/VsBrMedia.vue';
import VsBrArticleSidebar from '~/components/Modules/VsBrArticleSidebar.vue';
import VsBrRichText from '~/components/Modules/VsBrRichText.vue';
import useConfigStore from '~/stores/configStore.ts';

const { cookiesLoaded, cookiesAllowed } = useVerifyCookies(cookieValues.youtube);

const configStore = useConfigStore();

const props = defineProps<{
    module: object,
}>();
const module: any = props.module;

const articleSections: any[] = [];

let sidebarCount = -1;

for (let x = 0; x < module.sections.length; x++) {
    const nextSection = module.sections[x];
    let alignment = '';

    if (nextSection.quote || nextSection.image || nextSection.video) {
        sidebarCount += 1;

        if (sidebarCount % 2 !== 0) {
            alignment = 'left';
        } else {
            alignment = 'right';
        }
    } else {
        alignment = 'right';
    }

    nextSection.alignment = alignment;

    articleSections.push(nextSection);
}
</script>

<style lang="scss">
    .vs-article {
        &__header {
            margin-top: 0 !important;
        }

        &__wrapper {
            margin-bottom: 0 !important;
        }

        &-section {
            margin-bottom: 0 !important;
        }
    }

</style>
