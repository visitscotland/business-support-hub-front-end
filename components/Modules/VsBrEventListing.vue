<template>
    <VsRow v-if="data">
        <VsCol
            cols="12"
            lg="4"
            xxl="3"
        >
            <VsButton
                variant="secondary"
                icon="fa-regular fa-sliders"
                id="vsEventFilterModalToggleBtn"
                class="event-filter__toggle"
                @click.prevent="modalOpen(tabIndex)"
            >
                {{ configStore.getLabel('events-listings-module', 'filter') }}
            </VsButton>
            <!-- TODO: Add Close filters button label from CMS -->
            <VsModal
                :modal-id="`filterModal-${tabIndex}`"
                :modal-aria-label="configStore.getLabel('events-listings-module', 'filter')"
                close-btn-text="Close filters"
                class="event-filter__modal"
                :key="windowWidth >= MODAL_BREAKPOINT ? 'sidebar' : 'modal'"
                @hide="modalClose(tabIndex)"
            >
                <VsRow>
                    <div
                        :id="`modal-filter-target-${tabIndex}`"
                        class="event-filter__modal"
                    />
                    <div class="modal__footer mt-100">
                        <VsButton
                            class="w-100"
                            @click="modalClose(tabIndex)"
                        >
                            {{ configStore.getLabel('events-listings-module', 'apply') }}
                        </VsButton>
                    </div>
                </VsRow>
            </VsModal>
            <div
                class="d-none d-lg-block event__results"
            >
                {{ configStore.getLabel('essentials.pagination', 'results.result') }} ({{ data.total }})
            </div>
            
            <div
                aria-live="polite"
                class="sr-only"
            >
                {{ screenReaderResultsMessage }}
            </div>

            <div
                :id="`sidebar-filter-target-${tabIndex}`"
                class="event-filter__sidebar"
            />

        </VsCol>

        <VsCol
            cols="12"
            lg="8"
            xxl="9"
        >
            <div class="events-controls">
                <div class="col1">
                    <VsButton
                        v-if="selectedFilters.length > 0"
                        :rounded="false"
                        variant="primary"
                        size="md"
                        @click="clearAllFilters"
                    >
                        {{ configStore.getLabel('events-listings-module', 'clear-all') }}
                    </VsButton>

                    <VsButton
                        v-for="(selectedFilter, index) in selectedFilters"
                        :key="index"
                        :rounded="false"
                        variant="secondary"
                        size="md"
                        icon="fa-regular fa-xmark"
                        icon-position="right"
                        @click="removeSelectedFilter(selectedFilter.fieldId, selectedFilter.key, selectedFilter.value)"
                    >
                        <span class="sr-only">{{ configStore.getLabel('events-listings-module', 'remove-filter') }}</span>
                        {{ selectedFilter.label }}
                    </VsButton>
                </div>
                <div class="col2 event__results">
                    {{ configStore.getLabel('essentials.pagination', 'results.result') }} ({{ data.total }})
                </div>
                <div class="col3">
                    <VsDropdown variant="secondary">
                        <template #button-content>
                            {{ configStore.getLabel('events-listings-module', 'sort-by') }}: {{ selectedSortBy }}
                        </template>

                        <VsDropdownItem
                            v-for="item in props.eventData.sortBy"
                            :key="item.key"
                            :data-key="item.key"
                            @click="updateSort"
                        >
                            {{ item.label }}
                        </VsDropdownItem>
                    </VsDropdown>
                </div>
            </div>

            <div class="mt-150">
                <template v-if="data.results && data.results.length > 0">
                    <VsBrEventCard
                        v-for="(result, index) in featuredFirstResults"
                        :key="`${result.title}-${index}`"
                        :cta-href="result.cta.link"
                        :cta-icon="setIcon(result.cta.type)"
                        :cta-label="result.cta.label"
                        data-event-listing="True"
                        :is-featured="result.featured"
                    >
                        <template #event-card-header>
                            {{ result.title }}
                        </template>

                        <template
                            v-if="result.dates"
                            #event-card-date
                        >
                            {{ result.dates }}
                        </template>

                        <template #event-card-content>
                            <VsBody>
                                <VsBrRichText :input-content="result.summary" />
                            </VsBody>

                            <VsList unstyled>
                                <li v-if="result.times">
                                    <strong>{{ configStore.getLabel('events-listings-module', 'time') }}:</strong> {{ result.times }}
                                </li>
                                <li v-if="result.price">
                                    <strong>{{ configStore.getLabel('events-listings-module', 'price') }}:</strong> {{ result.price }}
                                </li>
                                <li v-if="result.location">
                                    <strong>{{ configStore.getLabel('events-listings-module', 'location') }}:</strong> {{ result.location }}
                                </li>
                                <li v-if="result.organiser">
                                    <strong>{{ configStore.getLabel('events-listings-module', 'organizer') }}:</strong> {{ result.organiser }}
                                </li>
                                <li v-if="result.registrationDeadline">
                                    <strong>{{ configStore.getLabel('events-listings-module', 'registration') }}: </strong> {{ result.registrationDeadline }}
                                </li>
                                <li v-if="result.contact">
                                    <strong>{{ configStore.getLabel('events-listings-module', 'contact') }}:</strong> {{ result.contact }}
                                </li>
                            </VsList>
                        </template>
                    </VsBrEventCard>
                </template>

                <template v-else>
                    <VsBrEventCard>
                        <template #event-card-content>
                            {{ configStore.getLabel('essentials.pagination', 'no-results-message') }}
                        </template>
                    </VsBrEventCard>
                </template>
            </div>

            <VsPagination
                v-if="numberOfPages > 1"
                class="mt-300"
                :of-label="configStore.getLabel('essentials.pagination', 'page.of')"
                :next-button-label="configStore.getLabel('essentials.pagination', 'page.next')"
                :number-of-pages="numberOfPages"
                :page-label="configStore.getLabel('essentials.pagination', 'page.page')"
                :previous-button-label="configStore.getLabel('essentials.pagination', 'page.previous')"
                v-model="currentPage"
                @page-click="(page: number) => currentPage = page"
            />
        </VsCol>
    </VsRow>
    <Teleport
        :to="teleportTarget"
    >
        <VsBrFilter
            :class="isModalOpen ? 'onMobile' : ''"
            :filters="props.eventData.filters"
            :filter-id="filterId"
            ref="filter"
            @filter-updated="updateSelectedFilters"
        />
    </Teleport>
</template>

<script setup lang="ts">
/* eslint no-undef: 0*/
/* eslint-disable @typescript-eslint/no-dynamic-delete */

import {
    onMounted,
    onBeforeUnmount,
    ref,
    computed,
} from 'vue';
import {
    VsBody,
    VsButton,
    VsCol,
    VsDropdown,
    VsDropdownItem,
    VsList,
    VsModal,
    VsPagination,
    VsRow,
} from '@visitscotland/component-library/components';
import useConfigStore from '~/stores/configStore.ts';
import VsBrRichText from './VsBrRichText.vue';
import VsBrFilter from './VsBrFilter.vue';
import VsBrEventCard from '../ProductComponents/VsBrEventCard.vue';
import useTrainingEventsStore from '~/stores/trainingEventsStore.ts';
import type { EventsCategories } from '~/types/types.ts';

const props = defineProps<{
    eventData: any,
    moduleId: string,
    tabIndex: number,
}>();

type SelectedFilter = {
    fieldId: string;
    key: string;
    label: string;
    value: boolean;
};

type Result = {
    anchor?: string;
    contact?: string;
    cta?: {
        label: string;
        link: string;
        type: string;
    };
    dates: string;
    featured?: boolean;
    organiser: string;
    price: string;
    registrationDeadline?: string | null;
    summary: string;
    times: string;
    title: string;
    type: string;
}

const configStore = useConfigStore();
const query = ref<any>({
    sort: 'date',
});
const currentPage = ref<number>(1);
const selectedSortBy = ref(props.eventData.sortBy[0].label);
const selectedFilters = ref<SelectedFilter[]>([]);
const filterId = props.eventData.title.split(' ')[0].toLowerCase();
const filter = ref();
const trainingEventsStore = useTrainingEventsStore();

// For the modal
const app = getCurrentInstance();
const emitter = app?.appContext.config.globalProperties.emitter;
const isModalOpen = ref<boolean>(false);
const windowWidth = ref<number>(0);
const MODAL_BREAKPOINT = 991.98;

const teleportTarget = ref(`#sidebar-filter-target-${props.tabIndex}`);

const tabIdMap: Record<number, EventsCategories> = {
    0: 'training',
    1: 'industry',
    2: 'travel',
};

// Call the api to get the event card data.
const { data }: { data: any } = await useFetch(props.eventData.baseEndPoint, {
    query: query.value,
});

const totalResults = computed(() => data.value.total);
const numberOfPages = computed(() => Math.ceil(totalResults.value / data.value.pageSize));

// Extract the feature event, if any, and move it to the start of the results.
const featuredFirstResults = computed(() => [
    ...data.value.results.filter((result: Result) => result.featured),
    ...data.value.results.filter((result: Result) => !result.featured),
]);

// Update the sort query parameter.
const updateSort = (event: Event) => {
    const eventTarget = event.target as HTMLButtonElement;
    const key = eventTarget.dataset.key;
    const label = eventTarget.textContent;

    query.value.sort = key;
    currentPage.value = 1;
    selectedSortBy.value = label;
};

// Remove a filter from the selected filters and api query parameters.
const removeSelectedFilter = (fieldId: string, key: string, value: string | boolean) => {
    // Remove filter from API query.
    const queryIndex = query.value[key].indexOf(value);

    if (queryIndex > -1) {
        query.value[key].splice(queryIndex, 1);
    } else {
        delete query.value[key];
    }

    // Remove filter from selectedFilters list.
    const index = selectedFilters.value.findIndex((el) => el.key === key);
    if (index > -1) {
        selectedFilters.value.splice(index, 1);
    }

    if(key.endsWith('start-date')) {
        trainingEventsStore.selectedStartDate[tabIdMap[props.tabIndex]] = undefined;
    }

    if(key.endsWith('end-date')) {
        trainingEventsStore.selectedEndDate[tabIdMap[props.tabIndex]] = undefined;
    }

    // Clear the filter input field.
    filter.value.resetOne(fieldId);

    // Reset pagination.
    currentPage.value = 1;
};

// Update the selected filters when a filter input is changed.
const updateSelectedFilters = (payload: any) => {
    const {
        fieldId,
        key,
        label,
        type,
        value,
    } = payload;

    if (value && query.value[key] && !query.value[key].includes(value) && type !== 'date') {
        query.value[key].push(value);
        // Add filter to selectedFilters list.
        selectedFilters.value.push({
            fieldId,
            key,
            label,
            value,
        });
    } else if (value && (!query.value[key] || type === 'date')) {
        query.value[key] = [value];

        // If date input then remove any previous from or to filters before adding a new one.
        if (type === 'date') {
            const index = selectedFilters.value.findIndex((el) => el.key === key);
            if (index > -1) {
                selectedFilters.value.splice(index, 1);
            }
        }

        // Add filter to selectedFilters list.
        selectedFilters.value.push({
            fieldId,
            key,
            label,
            value,
        });
    } else {
        removeSelectedFilter(fieldId, key, value);
    }

    // Reset pagination.
    currentPage.value = 1;
};

// Update page query parameter when the page number updates.
watch(currentPage, (newPage, oldPage) => {
    if (newPage === 1) {
        delete query.value.page;
    } else if (oldPage !== newPage) {
        query.value.page = newPage;
    }

    // Scroll to the top of the listing when the pagination changed.
    const element = document.getElementById(props.moduleId);
    element?.scrollIntoView({
        behavior: 'smooth',
    });
});

// Update the screen reader results message when the data changes.
watch(data, () => updateScreenReaderResultsMessage());

// Clear all filters and remove all query parameters.
const clearAllFilters = () => {
    // Delete all parameters from the query.
    Object.keys(query.value).forEach((key) => {
        if (key !== 'sort') {
            delete query.value[key];
        } else {
            query.value[key] = 'date';
        }
    });
    
    // Reset pagination, sort by and selected filters to defaults.
    currentPage.value = 1;
    selectedSortBy.value = props.eventData.sortBy[0].label;
    selectedFilters.value = [];
    trainingEventsStore.selectedStartDate[tabIdMap[props.tabIndex]] = new Date;
    trainingEventsStore.selectedEndDate[tabIdMap[props.tabIndex]] = undefined;

    // Clear all filter input fields.
    filter.value.resetAll();
};

// Map the linkType to an icon name;
const setIcon = (linkType: string) => {
    if (linkType === 'EXTERNAL') {
        return 'external-link';
    } if (linkType === 'INTERNAL') {
        return 'internal-link';
    }

    return undefined;
};

const screenReaderResultsMessage = ref('');
// Set text to update screenreaders when the results change.
function updateScreenReaderResultsMessage() { 
    const selectedFilterLabels = selectedFilters.value.map((filter) => filter.label).join(', ');

    const numberOfResults = `${data.value.total} ${configStore.getLabel('essentials.pagination', 'results.result')}
        ${configStore.getLabel('events-listings-module', 'found')}`;
    const sortedBy = `${configStore.getLabel('events-listings-module', 'sort-by')} ${selectedSortBy.value}`;
    const filters = selectedFilters.value.length > 0 ? `${configStore.getLabel('events-listings-module', 'matching')} 
        ${selectedFilterLabels}` : '';
    const page = data.value.total > 0
        ? `
            ${configStore.getLabel('essentials.pagination', 'page.page')} 1 
            ${configStore.getLabel('essentials.pagination', 'page.of')} ${numberOfPages.value}.`
        : '';

    screenReaderResultsMessage.value = `${numberOfResults} ${filters}. ${sortedBy}. ${page}`;
};

const updateWidth = () => {
    windowWidth.value = window.innerWidth;
};

onMounted(() => {
    updateWidth();
    window.addEventListener('resize', updateWidth);
    updateScreenReaderResultsMessage();
});

onBeforeUnmount(() => {
    window.removeEventListener('resize', updateWidth);
});

async function modalOpen(tabIndex: string | number) {
    emitter.emit('showModal', `filterModal-${tabIndex}`);
    isModalOpen.value = true;
    await nextTick();
    teleportTarget.value = `#modal-filter-target-${tabIndex}`;
};

async function modalClose(tabIndex: string | number) {
    emitter.emit('hideModal');
    isModalOpen.value = false;
    await nextTick();

    //If modal closes due to window resize, then snap into sidebar
    if(windowWidth.value >= MODAL_BREAKPOINT) {
        teleportTarget.value = `#sidebar-filter-target-${tabIndex}`;
    } else { //otherwise stay in the modal until its unloaded
        setTimeout(() => {
            teleportTarget.value = `#sidebar-filter-target-${tabIndex}`;
        }, 300); 
    }
}

watch(windowWidth, (newWidth) => {
    if (newWidth >= MODAL_BREAKPOINT && isModalOpen.value) {
        modalClose(props.tabIndex);
    }
});
</script>

<style lang="scss">
.event__results {
    font-size: 1.5rem;
    font-weight: 600;
    margin: 0.25rem 0 1.75rem;

    @media (max-width: 991.98px) {
        margin: 1rem 0;
    }
}

.events-controls {
    display: grid;
    grid-template-columns: 1fr auto;
    grid-gap: 10px;
    padding: 0 1rem;

    @media (max-width: 991.98px) {
        grid-template-columns: 1fr;
    }

    .col1 {
        display: flex;
        flex-wrap: wrap;
        gap: 0.5rem;
    }

    .col2 {
        @media (min-width: 991.98px) {
            display: none;
        }
    }
}

.vs-filter {
    @media (max-width: 991.98px) {
        padding: 0 0.5rem;
    }
}

.event-filter {
    &__toggle {
        display: block;
        width: 100%;
        margin-bottom: 1rem;

        @media(min-width: 991.98px) {
            display: none;
        }
    }

    &__sidebar {
        @media(max-width: 991.98px) {
            display: none;
        }

        @media(min-width: 991.98px) {
            display: block;
        }
    }
}
</style>
