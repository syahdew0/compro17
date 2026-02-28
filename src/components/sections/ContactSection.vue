<template>
  <section class="section-container">
    <div class="relative overflow-hidden rounded-[2rem] p-6 md:p-10">
      <div class="absolute inset-0 bg-gradient-to-br from-white via-slate-50 to-accent"></div>
      <div class="absolute -top-20 -right-20 h-64 w-64 rounded-full bg-primary/18 blur-3xl"></div>
      <div class="absolute -bottom-24 -left-24 h-72 w-72 rounded-full bg-slate-200/25 blur-3xl"></div>

      <div class="relative grid grid-cols-1 items-stretch gap-8 lg:grid-cols-[1.05fr_1fr] lg:gap-10">
        <div class="card border-slate-200/80 bg-white/85 p-8 md:p-10">
          <span class="section-kicker">
            {{ sectionState.badge }}
          </span>
          <h2 class="mt-5 text-4xl font-bold leading-tight text-secondary md:text-5xl">
            {{ sectionState.title }}
          </h2>
          <p class="mt-5 max-w-xl text-lg leading-relaxed text-slate-600">
            {{ sectionState.subtitle }}
          </p>
          <router-link
            to="/contact"
            class="btn-primary mt-8"
          >
            Hubungi Sekarang
            <i class="fas fa-arrow-right text-sm"></i>
          </router-link>
        </div>

        <div class="grid content-start gap-4">
          <div
            v-for="(info, index) in sectionState.contactInfo"
            :key="index"
            class="card border-slate-200 bg-white p-5 md:p-6"
          >
            <div class="flex items-start gap-4">
              <div class="flex h-12 w-12 items-center justify-center rounded-xl bg-gradient-to-br from-primary to-red-500 text-white">
                <i :class="info.icon || 'fas fa-info'" class="text-lg"></i>
              </div>
              <div class="min-w-0">
                <h3 class="font-bold text-slate-900">{{ info.title }}</h3>
                <a
                  v-if="info.link || info.Link"
                  :href="info.link || info.Link"
                  class="mt-1 block break-all text-slate-600 transition-colors hover:text-primary"
                >
                  {{ info.link || info.Link }}
                </a>
                <p v-else class="mt-1 text-slate-600">{{ info.content }}</p>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
import { ref, watch, onMounted } from 'vue';

const HOME_PAGE = 'Home';
const HOME_STORAGE_KEY = `customPageData:${HOME_PAGE}`;

/* global defineProps */
const props = defineProps({
  pageData: {
    type: Object,
    default: () => ({}),
  },
});

const baseSection = {
  badge: 'Hubungi Kami',
  title: 'Mari Diskusikan Kebutuhan Bisnis Anda',
  subtitle: 'Hubungi kami untuk konsultasi awal dan temukan solusi paling tepat untuk perusahaan Anda',
  contactInfo: [
    {
      icon: 'fas fa-phone',
      title: 'Telepon',
      link: 'tel:+6281234567890',
    },
    {
      icon: 'fas fa-envelope',
      title: 'Email',
      link: 'mailto:hello@companyprofile.com',
    },
    {
      icon: 'fas fa-map-marker-alt',
      title: 'Alamat',
      content: 'Jakarta, Indonesia',
    },
  ],
};

const sectionState = ref({ ...baseSection });

const getCachedHomeData = () => {
  if (typeof window === 'undefined') return null;
  try {
    const raw = localStorage.getItem(HOME_STORAGE_KEY);
    return raw ? JSON.parse(raw) : null;
  } catch (error) {
    console.warn('Failed to read cached home data', error);
    return null;
  }
};

const parse = (data) => {
  if (!data) return null;
  if (typeof data === 'string') {
    try {
      return JSON.parse(data);
    } catch (err) {
      return null;
    }
  }
  return data;
};

const getItemByTag = (tag, allData) => {
  const section = allData?.[tag];
  if (!section) return [];
  const parseItem = (item) => parse(item) || {};
  return Array.isArray(section) ? section.map(parseItem) : [parseItem(section)];
};

const applyContentFromProps = () => {
  const cached = getCachedHomeData();
  const source =
    (props.pageData && Object.keys(props.pageData || {}).length && props.pageData) ||
    cached ||
    {};

  const getField = (obj, key1, key2) => (obj ? obj[key1] || obj[key2] || '' : '');

  const badgeObj = getItemByTag('contact_home_badge20', source)[0] || {};
  const mainObj = getItemByTag('contact_home_main20', source)[0] || {};
  const infoObjs = getItemByTag('contact_home_info20', source);

  sectionState.value = {
    badge: getField(badgeObj, 'title', 'content') || baseSection.badge,
    title: getField(mainObj, 'title', 'heading') || baseSection.title,
    subtitle: getField(mainObj, 'content', 'subtitle') || baseSection.subtitle,
    contactInfo: infoObjs.length > 0
      ? infoObjs.map(info => ({
          icon: getField(info, 'icon', 'iconClass'),
          title: getField(info, 'title', 'name'),
          link: getField(info, 'link', 'Link'),
          content: getField(info, 'content', 'description'),
        }))
      : baseSection.contactInfo,
  };
};

watch(
  () => props.pageData,
  () => applyContentFromProps(),
  { deep: true, immediate: true }
);

onMounted(() => {
  applyContentFromProps();
});
</script>
