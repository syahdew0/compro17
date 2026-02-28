<template>
  <nav class="sticky top-0 z-50 border-b border-slate-200/70 bg-white/90 backdrop-blur-md">
    <div class="mx-auto max-w-7xl px-4 py-3 sm:px-6 lg:px-8">
      <div class="flex h-16 items-center justify-between rounded-full border border-slate-200 bg-white px-4 shadow-sm sm:px-6">
        <!-- Logo -->
        <router-link to="/" class="flex items-center space-x-2">
          <img
            v-if="showLogo"
            :src="logo"
            alt="Logo"
            class="h-10 w-auto"
            @error="logoError = true"
          />
          <span class="text-2xl font-bold text-primary" :class="{ 'text-xl': showLogo }">
            {{ siteTitle }}
          </span>
        </router-link>

        <!-- Desktop Menu -->
        <div class="hidden md:flex items-center gap-2">
          <router-link
            v-for="(item, index) in menus"
            :key="item.id"
            :to="getMenuTo(item)"
            :target="item.target"
            :class="[
              'rounded-full px-4 py-2 font-semibold transition-colors',
              index === menus.length - 1
                ? 'bg-gradient-to-r from-primary to-red-500 text-white hover:opacity-90'
                : 'text-slate-700 hover:text-primary'
            ]"
          >
            {{ item.title }}
          </router-link>
        </div>

        <!-- Mobile Menu Button -->
        <button
          @click="mobileMenuOpen = !mobileMenuOpen"
          class="rounded-lg p-2 hover:bg-slate-100 md:hidden"
        >
          <i :class="mobileMenuOpen ? 'fas fa-times' : 'fas fa-bars'" class="text-xl"></i>
        </button>
      </div>
    </div>

    <!-- Mobile Menu -->
    <div
      v-if="mobileMenuOpen"
      class="border-t border-slate-200 bg-white md:hidden"
    >
      <div class="px-4 py-3 space-y-3">
        <router-link
          v-for="item in menus"
          :key="item.id"
          :to="getMenuTo(item)"
          :target="item.target"
          @click="mobileMenuOpen = false"
          class="block py-2 text-slate-700 hover:text-primary font-medium transition-colors"
        >
          {{ item.title }}
        </router-link>
      </div>
    </div>
  </nav>
</template>

<script setup>
import { ref, onMounted, computed } from 'vue';
import axios from 'axios';
import API_ENDPOINTS, { API_URL } from '@/config/api';

/* global defineProps */
const props = defineProps({
  settings: { type: Object, default: () => ({}) },
  menuItems: { type: Array, default: () => [] },
});

const logo = ref('');
const logoError = ref(false);
const menus = ref([]);
const mobileMenuOpen = ref(false);

const siteTitle = computed(() => {
  return (
    props.settings?.site_title ||
    props.settings?.siteTitle ||
    props.settings?.title ||
    'Company Profile'
  );
});
const showLogo = computed(() => Boolean(logo.value) && !logoError.value);

const defaultMenuItems = [
  { id: 1, title: 'Home', path: '/', target: '_self', parent_id: null },
  { id: 2, title: 'Listing', path: '/listing', target: '_self', parent_id: null },
  { id: 3, title: 'About', path: '#about', target: '_self', parent_id: null },
  { id: 4, title: 'Contact', path: '/contact', target: '_self', parent_id: null },
  { id: 5, title: 'Help', path: '/help', target: '_self', parent_id: null },
];

const getMenuTo = (item) => {
  const rawPath = item?.path || '/';
  if (typeof rawPath === 'string' && rawPath.startsWith('#')) {
    return { path: '/', hash: rawPath };
  }
  return rawPath;
};

// Helper to join URL paths
const joinUrl = (base, path) => {
  if (!path) return base;
  const cleanBase = base.replace(/\/$/, '');
  const cleanPath = path.replace(/^\//, '');
  return `${cleanBase}/${cleanPath}`;
};

const fetchLogo = async () => {
  try {
    const res = await axios.get(API_ENDPOINTS.settingLogo);
    const raw = res?.data?.data || res?.data || {};
    const candidate = raw.logo || raw.icon || raw.value;
    logoError.value = false;
    if (candidate) {
      logo.value = /^https?:\/\//i.test(candidate) ? candidate : joinUrl(API_URL, candidate);
    } else {
      logo.value = '';
    }
  } catch (error) {
    console.warn('Failed to fetch logo, using settings', error);
    logoError.value = false;
    logo.value = props.settings?.logo || '';
  }
};

const fetchMenu = async () => {
  try {
    const menuGroup = window.MENU_GROUP_SLUG || 'main';
    const response = await axios.get(API_ENDPOINTS.menuListByGroup(menuGroup));
    const items = response?.data?.data || response?.data || [];
    
    if (items.length > 0) {
      menus.value = [...items]
        .sort((a, b) => {
          const orderA = Number.isFinite(Number(a?.order)) ? Number(a.order) : Number.MAX_SAFE_INTEGER;
          const orderB = Number.isFinite(Number(b?.order)) ? Number(b.order) : Number.MAX_SAFE_INTEGER;

          if (orderA !== orderB) return orderA - orderB;

          const idA = Number.isFinite(Number(a?.id)) ? Number(a.id) : Number.MAX_SAFE_INTEGER;
          const idB = Number.isFinite(Number(b?.id)) ? Number(b.id) : Number.MAX_SAFE_INTEGER;
          return idA - idB;
        })
        .map(item => ({
          id: item.id,
          title: item.title || item.label || item.name || 'Tanpa Judul',
          path: item.path || item.url || item.link || '/',
          target: item.target || (item.open_in_new_tab ? '_blank' : '_self'),
          parent_id: item.parent_id || null,
          order: item.order,
        }));
    } else {
      menus.value = defaultMenuItems;
    }
  } catch (error) {
    console.warn('Failed to fetch menu, using defaults', error);
    menus.value = defaultMenuItems;
  }
};

onMounted(() => {
  fetchLogo();
  fetchMenu();
});
</script>
