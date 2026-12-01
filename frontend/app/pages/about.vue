<script setup lang="ts">
definePageMeta({
  layout: "empty",
});
</script>

<template>
  <div
    class="page flex flex-col gap-16 bg-main min-h-screen text-amber-50/90 pb-20"
  >
    <SectionsAboutHero />

    <!-- Section 3: Connect & Project Links (New Added Section) -->
    <SectionsConnectAndProjectLinks />

    <!-- Section 2: Portfolio & Developer Spotlight -->
    <SectionsPassionAndCode />
  </div>
</template>
