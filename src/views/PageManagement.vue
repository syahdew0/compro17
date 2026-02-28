<template>
  <main class="text-slate-900">
    <section id="home"><HeroSection :pageData="pageData" /></section>
    <section id="about" class="ui-band ui-band-soft"><AboutSection :pageData="pageData" /></section>
    <section id="properties" class="ui-band ui-band-white"><CompanyListSection :pageData="pageData" /></section>
    <section id="services" class="ui-band ui-band-soft"><ServicesSection :pageData="pageData" /></section>
    <section id="testimonials" class="ui-band ui-band-white"><TestimonialsSection :pageData="pageData" /></section>
    <section id="faq" class="ui-band ui-band-soft"><FAQSection :pageData="pageData" /></section>
    <section id="contact" class="ui-band ui-band-white"><ContactSection :pageData="pageData" /></section>
  </main>
</template>

<script setup>
import { ref, onMounted } from 'vue';
import axios from 'axios';
import API_ENDPOINTS from '@/config/api';
import HeroSection from '@/components/sections/HeroSection.vue';
import AboutSection from '@/components/sections/AboutSection.vue';
import CompanyListSection from '@/components/sections/companyListSection.vue';
import ServicesSection from '@/components/sections/ServicesSection.vue';
import TestimonialsSection from '@/components/sections/TestimonialsSection.vue';
import FAQSection from '@/components/sections/FAQSection.vue';
import ContactSection from '@/components/sections/ContactSection.vue';

const HOME_PAGE = 'Home';
const HOME_STORAGE_KEY = `customPageData:${HOME_PAGE}`;

const pageData = ref({});

const fetchPageData = async () => {
  try {
    const response = await axios.get(API_ENDPOINTS.customPages, {
      params: {
        isFrontend: true,
        page: HOME_PAGE,
      },
    });
    
    const data = response?.data?.data || response?.data || {};
    pageData.value = data;
    
    // Cache to localStorage
    localStorage.setItem(HOME_STORAGE_KEY, JSON.stringify(data));
  } catch (error) {
    console.warn('Failed to fetch page data, using cached data', error);
    
    // Try to load from cache
    try {
      const cached = localStorage.getItem(HOME_STORAGE_KEY);
      if (cached) {
        pageData.value = JSON.parse(cached);
      }
    } catch (cacheError) {
      console.error('Failed to load cached data', cacheError);
    }
  }
};

onMounted(() => {
  fetchPageData();
});
</script>

<style scoped>
.ui-band {
  position: relative;
  overflow: hidden;
}

.ui-band::before {
  content: '';
  position: absolute;
  inset: 0;
  pointer-events: none;
}

.ui-band-soft {
  background: linear-gradient(180deg, rgba(250, 251, 255, 0.9), rgba(245, 247, 252, 0.9));
}

.ui-band-soft::before {
  background-image:
    radial-gradient(circle at 8% 18%, rgba(198, 61, 54, 0.09), transparent 22%),
    radial-gradient(circle at 90% 80%, rgba(148, 163, 184, 0.14), transparent 24%);
}

.ui-band-white {
  background: linear-gradient(180deg, rgba(255, 255, 255, 0.96), rgba(248, 250, 252, 0.9));
}

.ui-band-white::before {
  background-image:
    linear-gradient(rgba(148, 163, 184, 0.08) 1px, transparent 1px),
    linear-gradient(90deg, rgba(148, 163, 184, 0.08) 1px, transparent 1px);
  background-size: 42px 42px;
  opacity: 0.2;
}
</style>
