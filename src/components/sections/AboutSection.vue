<template>
  <section class="section-container">
    <div class="about-shell relative overflow-hidden rounded-[2rem] p-6 md:p-10 lg:p-12">
      <div class="absolute -top-20 -right-16 h-56 w-56 rounded-full bg-primary/20 blur-3xl"></div>
      <div class="absolute -bottom-20 -left-16 h-52 w-52 rounded-full bg-slate-300/35 blur-3xl"></div>

      <div class="relative">
        <div class="mx-auto mb-10 max-w-4xl text-center">
          <span class="section-kicker">
            {{ sectionState.badge }}
          </span>
          <h2 class="mt-5 text-4xl font-bold leading-tight text-secondary md:text-5xl">
            {{ sectionState.title }}
          </h2>
          <p class="mt-5 text-base leading-relaxed text-slate-600 md:text-lg">
            {{ sectionState.content }}
          </p>
        </div>

        <div class="grid grid-cols-1 items-center gap-6 lg:grid-cols-[1fr_auto_1fr] lg:gap-8">
          <div class="grid grid-cols-1 gap-4">
            <div
              v-for="(attr, index) in leftAttributes"
              :key="index"
              class="card p-4"
            >
              <div class="mb-3 flex h-9 w-9 items-center justify-center rounded-lg bg-primary/10 text-primary">
                <i class="fas fa-check"></i>
              </div>
              <h4 class="font-semibold text-slate-900">{{ attr.title }}</h4>
              <p class="mt-1 text-sm text-slate-600">{{ attr.content }}</p>
            </div>
          </div>

          <div class="mx-auto w-full max-w-md lg:max-w-lg">
            <div class="relative overflow-hidden rounded-3xl border border-slate-200 shadow-xl shadow-slate-900/10">
              <img
                :src="sectionState.image"
                :alt="sectionState.title"
                class="h-[420px] w-full object-cover md:h-[520px]"
              />
              <div class="absolute inset-0 bg-gradient-to-t from-slate-900/55 via-transparent to-transparent"></div>
              <div class="absolute bottom-5 left-5 rounded-xl border border-white/70 bg-white/85 px-4 py-3 backdrop-blur-md">
                <p class="text-xs uppercase tracking-widest text-primary">Core Value</p>
                <p class="text-sm font-semibold text-secondary">Integrity, Innovation, Impact</p>
              </div>
            </div>
          </div>

          <div class="grid grid-cols-1 gap-4">
            <div
              v-for="(attr, index) in rightAttributes"
              :key="index"
              class="card p-4"
            >
              <div class="mb-3 flex h-9 w-9 items-center justify-center rounded-lg bg-primary/10 text-primary">
                <i class="fas fa-check"></i>
              </div>
              <h4 class="font-semibold text-slate-900">{{ attr.title }}</h4>
              <p class="mt-1 text-sm text-slate-600">{{ attr.content }}</p>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
import { ref, watch, onMounted, computed } from 'vue';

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
  badge: 'Profil Perusahaan',
  title: 'Mitra Strategis untuk Pertumbuhan Bisnis',
  content: 'Kami adalah perusahaan profesional yang berfokus pada solusi bisnis end-to-end. Dengan pendekatan berbasis data dan eksekusi yang disiplin, kami membantu organisasi meningkatkan efisiensi, mempercepat inovasi, dan mencapai target pertumbuhan.',
  image: 'https://images.unsplash.com/photo-1521737604893-d14cc237f11d?w=1800&q=80',
  attributes: [
    { title: 'Integritas', content: 'Komitmen pada standar kerja yang etis' },
    { title: 'Inovasi', content: 'Strategi adaptif untuk tantangan modern' },
    { title: 'Kolaboratif', content: 'Bekerja sebagai perpanjangan tim Anda' },
    { title: 'Berorientasi Hasil', content: 'Fokus pada dampak bisnis yang nyata' },
  ],
};

const sectionState = ref({ ...baseSection });
const leftAttributes = computed(() => {
  const attrs = sectionState.value?.attributes || [];
  return attrs.slice(0, Math.ceil(attrs.length / 2));
});
const rightAttributes = computed(() => {
  const attrs = sectionState.value?.attributes || [];
  return attrs.slice(Math.ceil(attrs.length / 2));
});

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

  const badgeObj = getItemByTag('about_badge20', source)[0] || {};
  const mainObj = getItemByTag('about_main20', source)[0] || {};
  const atributObjs = getItemByTag('about_atribut20', source);

  sectionState.value = {
    badge: getField(badgeObj, 'title', 'content') || baseSection.badge,
    title: getField(mainObj, 'title', 'heading') || baseSection.title,
    content: getField(mainObj, 'content', 'subtitle') || baseSection.content,
    image: getField(mainObj, 'image', 'url') || baseSection.image,
    attributes: atributObjs.length > 0
      ? atributObjs.map(attr => ({
          title: getField(attr, 'title', 'name'),
          content: getField(attr, 'content', 'description'),
        }))
      : baseSection.attributes,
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

<style scoped>
.about-shell {
  background:
    linear-gradient(130deg, rgba(255, 255, 255, 0.98), rgba(248, 250, 252, 0.98)),
    linear-gradient(180deg, rgba(198, 61, 54, 0.06), rgba(255, 255, 255, 0));
  border: 1px solid rgba(226, 232, 240, 0.9);
  box-shadow: 0 20px 60px -40px rgba(15, 23, 42, 0.28);
}
</style>
