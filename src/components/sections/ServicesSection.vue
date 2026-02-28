<template>
  <section class="section-container">
    <div class="section-head">
      <span class="section-kicker">{{ sectionState.badge }}</span>
      <h2 class="section-title">{{ sectionState.title }}</h2>
      <p class="section-subtitle">{{ sectionState.subtitle }}</p>
    </div>

    <div class="grid grid-cols-1 gap-7 md:grid-cols-2 lg:grid-cols-3">
      <article
        v-for="(service, index) in sectionState.items"
        :key="index"
        class="group card relative overflow-hidden p-8"
      >
        <div class="absolute -right-8 -top-8 h-24 w-24 rounded-full bg-secondary/20 opacity-60 transition-transform duration-500 group-hover:scale-125"></div>
        <div class="relative">
          <div class="mb-6 flex h-14 w-14 items-center justify-center rounded-2xl bg-gradient-to-br from-primary to-red-500 text-white shadow-lg shadow-red-900/20">
            <i :class="service.icon || 'fas fa-home'" class="text-2xl"></i>
          </div>
          <h3 class="mb-3 text-xl font-bold text-slate-900">
            {{ service.title }}
          </h3>
          <p class="text-slate-600">
            {{ service.content }}
          </p>
        </div>
      </article>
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
  badge: 'Layanan Kami',
  title: 'Solusi Bisnis Terintegrasi',
  subtitle: 'Layanan kami dirancang untuk membantu perusahaan bertumbuh lebih cepat dan berkelanjutan',
  items: [
    {
      icon: 'fas fa-lightbulb',
      title: 'Konsultasi Strategi',
      content: 'Menyusun arah bisnis berbasis data, tren pasar, dan prioritas organisasi'
    },
    {
      icon: 'fas fa-handshake',
      title: 'Pendampingan Eksekusi',
      content: 'Membantu implementasi inisiatif agar berjalan efektif, terukur, dan tepat waktu'
    },
    {
      icon: 'fas fa-diagram-project',
      title: 'Manajemen Proyek',
      content: 'Perencanaan, koordinasi, dan monitoring proyek lintas tim secara terstruktur'
    },
    {
      icon: 'fas fa-chart-line',
      title: 'Analisis Kinerja',
      content: 'Mengukur performa bisnis dengan dashboard KPI dan insight yang actionable'
    },
    {
      icon: 'fas fa-users-gear',
      title: 'Pelatihan Tim',
      content: 'Program pelatihan praktis untuk meningkatkan kapabilitas tim internal'
    },
    {
      icon: 'fas fa-headset',
      title: 'Dukungan Berkelanjutan',
      content: 'Tim kami siap mendampingi evaluasi dan optimasi setelah implementasi'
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

  const badgeObj = getItemByTag('service_badge20', source)[0] || {};
  const mainObj = getItemByTag('service_main20', source)[0] || {};
  const itemObjs = getItemByTag('service_item20', source);

  sectionState.value = {
    badge: getField(badgeObj, 'title', 'content') || baseSection.badge,
    title: getField(mainObj, 'title', 'heading') || baseSection.title,
    subtitle: getField(mainObj, 'content', 'subtitle') || baseSection.subtitle,
    items: itemObjs.length > 0
      ? itemObjs.map(item => ({
          icon: getField(item, 'icon', 'iconClass'),
          title: getField(item, 'title', 'name'),
          content: getField(item, 'content', 'description'),
        }))
      : baseSection.items,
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
