<template>
  <!-- Mounted before the announcements arrive, so screen readers announce them. -->
  <div role="status">
    <section
      v-if="announcements.length > 0"
      :aria-label="t('statusAnnouncements.label')"
      class="container px-3 pt-3"
    >
      <div
        v-for="announcement in announcements"
        :key="announcement.id"
        class="alert d-flex gap-2 mb-2"
        :class="announcement.kind === 'issue' ? 'alert-warning' : 'alert-info'"
      >
        <component
          :is="icons[announcement.kind]"
          class="announcement-icon flex-shrink-0"
          aria-hidden="true"
        />
        <p class="mb-0">
          <strong>{{ announcement.title }}</strong>
          {{ ' ' }}
          <span class="announcement-content">{{ announcement.content }}</span>
          {{ ' ' }}
          <a
            href="https://status.netwerkdigitaalerfgoed.nl"
            class="alert-link text-nowrap"
          >{{ t('statusAnnouncements.link') }}</a>
        </p>
      </div>
    </section>
  </div>
</template>

<script lang="ts" setup>
import {ref, watch} from 'vue';
import {useI18n} from 'vue-i18n';
import {useRoute} from 'vue-router';
import {ExclamationTriangleIcon, MegaphoneIcon, WrenchScrewdriverIcon} from '@heroicons/vue/20/solid';

// Announcements on the NDE status page titled “[TN] …”, served by
// https://github.com/netwerk-digitaal-erfgoed/services/tree/main/apps/status-announcements
interface Announcement {
  id: number;
  title: string;
  content: string;
  kind: 'issue' | 'maintenance' | 'info';
}

const {t} = useI18n();
const route = useRoute();
const announcements = ref<Announcement[]>([]);

const icons = {
  issue: ExclamationTriangleIcon,
  maintenance: WrenchScrewdriverIcon,
  info: MegaphoneIcon,
};

const url = import.meta.env.VITE_STATUS_ANNOUNCEMENTS_URL;

// Fetch again on every navigation, so announcements stay current during a
// visit; the browser caches the response for a minute.
watch(
  () => route.path,
  async (_path, _previousPath, onCleanup) => {
    if (!url) return;
    // A response to an earlier navigation must not overwrite a newer one.
    const controller = new AbortController();
    onCleanup(() => controller.abort());
    try {
      const response = await fetch(`${url}?service=TN`, {signal: controller.signal});
      if (response.ok) {
        announcements.value = await response.json();
      }
    } catch {
      // Without announcements the page works as before.
    }
  },
  {immediate: true},
);
</script>

<style scoped>
.announcement-icon {
  width: 1.25rem;
  height: 1.25rem;
  margin-top: 0.2rem;
}

.announcement-content {
  white-space: pre-line;
}
</style>
