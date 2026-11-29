<script setup lang="ts">
import AppNav from '~/components/AppNav.vue'
import HeroSection from '~/components/HeroSection.vue'
import CountdownSection from '~/components/CountdownSection.vue'
import StorySection from '~/components/StorySection.vue'
import EventSection from '~/components/EventSection.vue'
import FamilySection from '~/components/FamilySection.vue'
import SiteFooter from '~/components/SiteFooter.vue'

useReveal()
useResetScrollOnEntry()
</script>

<template>
  <div class="page">
    <AppNav />
    <main>
      <HeroSection />
      <EventSection />
      <CountdownSection />
      <StorySection />
      <FamilySection />
    </main>
    <SiteFooter />
  </div>
</template>
