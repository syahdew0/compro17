<template>
  <section class="hero-shell relative overflow-hidden">
    <div class="hero-lines absolute inset-0"></div>
    <div class="hero-glow absolute inset-0"></div>

    <div class="relative mx-auto max-w-7xl px-4 pb-8 pt-10 sm:px-6 md:px-8 lg:px-10 lg:pb-12">
      <div class="hero-panel rounded-[2rem] p-5 sm:p-7 md:p-9">
        <div class="grid items-center gap-8 lg:grid-cols-[1.05fr_0.95fr] lg:gap-10">
          <div class="order-2 lg:order-1">
            <p class="text-sm font-semibold uppercase tracking-[0.16em] text-slate-500">
              {{ sectionState.badge }}
            </p>
            <h1 class="mt-3 text-4xl font-extrabold leading-[1.05] text-secondary md:text-5xl lg:text-6xl">
              {{ sectionState.title }}
            </h1>
            <p class="mt-5 max-w-2xl text-base leading-relaxed text-slate-600 md:text-2xl">
              {{ sectionState.subtitle }}
            </p>

            <div class="mt-7 flex flex-wrap gap-3">
              <router-link :to="sectionState.primaryButton.link" class="btn-primary">
                {{ sectionState.primaryButton.text }}
              </router-link>
              <router-link :to="sectionState.secondaryButton.link" class="btn-secondary">
                {{ sectionState.secondaryButton.text }}
              </router-link>
            </div>

            <div class="mt-6 inline-flex items-center gap-3 rounded-2xl border border-slate-200 bg-slate-50 px-4 py-3">
              <div class="flex h-12 w-12 items-center justify-center rounded-full border-2 border-primary/30 bg-white text-primary">
                <i class="fas fa-shield-alt"></i>
              </div>
              <p class="text-sm font-bold text-secondary">{{ securityLabel }}</p>
            </div>
          </div>

          <div class="order-1 lg:order-2">
            <div class="hero-image-card relative overflow-hidden rounded-[1.8rem]">
              <img
                :src="sectionState.image"
                :alt="sectionState.imageTitle"
                class="h-full w-full object-cover"
              />
            </div>
            <div class="mt-4 flex flex-wrap gap-2">
              <div
                v-for="(attr, index) in sectionState.attributes"
                :key="index"
                class="rounded-full border border-slate-300 bg-white px-4 py-1.5 text-xs font-semibold text-slate-700"
              >
                {{ attr.value }} - {{ attr.label }}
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

// Storage key untuk cache
const HOME_PAGE = 'Home';
const HOME_STORAGE_KEY = `customPageData:${HOME_PAGE}`;

/* global defineProps */
const props = defineProps({
  pageData: {
    type: Object,
    default: () => ({}),
  },
});

// Base/default values
const baseSection = {
  badge: 'Company Profile',
  title: 'Mendorong Pertumbuhan',
  highlight: 'Bisnis Profesional',
  subtitle: 'Kami membantu perusahaan membangun strategi, mengeksekusi proyek, dan mencapai hasil yang terukur.',
  primaryButton: { text: 'Lihat Layanan', link: '/#services' },
  secondaryButton: { text: 'Hubungi Tim Kami', link: '/contact' },
  image: 'https://images.unsplash.com/photo-1521737604893-d14cc237f11d?w=1800&q=80',
  imageTitle: 'Kolaborasi Tim Profesional',
  attributes: [
    { value: '10+', label: 'Tahun Pengalaman' },
    { value: '150+', label: 'Klien Korporat' },
    { value: '98%', label: 'Kepuasan Klien' },
  ],
};

const sectionState = ref({ ...baseSection });
const securityLabel = 'Keamanan Data Terjamin';

// Helper: get cached home data from localStorage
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

// Helper: parse JSON string or return object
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

// Helper: get item by tag from all data
const getItemByTag = (tag, allData) => {
  const section = allData?.[tag];
  if (!section) return [];
  const parseItem = (item) => parse(item) || {};
  return Array.isArray(section) ? section.map(parseItem) : [parseItem(section)];
};

// Apply content from props or cache
const applyContentFromProps = () => {
  const cached = getCachedHomeData();
  const source =
    (props.pageData && Object.keys(props.pageData || {}).length && props.pageData) ||
    cached ||
    {};

  const getField = (obj, key1, key2) => (obj ? obj[key1] || obj[key2] || '' : '');

  // Get data from tags
  const badgeObj = getItemByTag('home_badge20', source)[0] || {};
  const mainObj = getItemByTag('home_main20', source)[0] || {};
  const primaryBtnObj = getItemByTag('home_buttonDaftar20', source)[0] || {};
  const secondaryBtnObj = getItemByTag('home_buttonKonsul20', source)[0] || {};
  const imageTitleObj = getItemByTag('home_image_title20', source)[0] || {};
  const atributObjs = getItemByTag('home_atribut20', source);

  sectionState.value = {
    badge: getField(badgeObj, 'title', 'content') || baseSection.badge,
    title: getField(mainObj, 'title', 'heading') || baseSection.title,
    highlight: getField(mainObj, 'highlight', 'subtitle') || baseSection.highlight,
    subtitle: getField(mainObj, 'content', 'subtitle') || baseSection.subtitle,
    primaryButton: {
      text: getField(primaryBtnObj, 'title', 'text') || baseSection.primaryButton.text,
      link: getField(primaryBtnObj, 'link', 'url') || baseSection.primaryButton.link,
    },
    secondaryButton: {
      text: getField(secondaryBtnObj, 'title', 'text') || baseSection.secondaryButton.text,
      link: getField(secondaryBtnObj, 'link', 'url') || baseSection.secondaryButton.link,
    },
    image: getField(imageTitleObj, 'image', 'url') || baseSection.image,
    imageTitle: getField(imageTitleObj, 'title', 'text') || baseSection.imageTitle,
    attributes: atributObjs.length > 0
      ? atributObjs.map(attr => ({
          value: getField(attr, 'title', 'value'),
          label: getField(attr, 'content', 'label'),
        }))
      : baseSection.attributes,
  };
};

// Watch for pageData changes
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
.hero-shell {
  min-height: auto;
}

.hero-lines {
  background:
    linear-gradient(rgba(148, 163, 184, 0.1) 1px, transparent 1px),
    linear-gradient(90deg, rgba(148, 163, 184, 0.1) 1px, transparent 1px);
  background-size: 46px 46px;
  opacity: 0.22;
}

.hero-panel {
  background: linear-gradient(145deg, rgba(255, 255, 255, 0.98), rgba(248, 250, 252, 0.98));
  border: 1px solid rgba(226, 232, 240, 0.8);
  box-shadow: 0 30px 70px -40px rgba(15, 23, 42, 0.25);
}

.hero-glow {
  background:
    radial-gradient(circle at 12% 8%, rgba(198, 61, 54, 0.11), transparent 30%),
    radial-gradient(circle at 88% 88%, rgba(148, 163, 184, 0.18), transparent 34%);
}

.hero-image-card {
  height: 300px;
}

@media (min-width: 768px) {
  .hero-image-card {
    height: 420px;
  }
}

@media (min-width: 1024px) {
  .hero-image-card {
    height: 520px;
  }
}
</style>
