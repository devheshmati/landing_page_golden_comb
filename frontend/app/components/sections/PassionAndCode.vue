<script setup lang="ts">
import { ref, onMounted, onUnmounted, watch, nextTick } from "vue";

const sectionRef = ref<HTMLElement | null>(null);
const mainTitle = ref<HTMLElement | null>(null);
const textItemsRef = ref<HTMLElement | null>(null);
const showcaseRef = ref<HTMLElement | null>(null);

const { $gsap } = useNuxtApp();
const { isPreloading } = useUI();

let ctx: ReturnType<typeof $gsap.context> | undefined;

const prefersReducedMotion = () =>
  typeof window !== "undefined" &&
  window.matchMedia("(prefers-reduced-motion: reduce)").matches;

const showImmediately = () => {
  if (!sectionRef.value) return;
  const paragraphs = textItemsRef.value?.querySelectorAll("p") ?? [];

  $gsap.set(
    [sectionRef.value, mainTitle.value, ...paragraphs, showcaseRef.value],
    {
      clearProps: "transform,opacity,visibility",
      autoAlpha: 1,
      xPercent: 0,
      yPercent: 0,
    },
  );
};

const setupAnimation = () => {
  if (!sectionRef.value) return;

  ctx?.revert();

  if (prefersReducedMotion()) {
    showImmediately();
    return;
  }

  const paragraphs = textItemsRef.value?.querySelectorAll("p") ?? [];

  ctx = $gsap.context(() => {
    $gsap.set(sectionRef.value, {
      autoAlpha: 0,
    });

    $gsap.set(mainTitle.value, {
      autoAlpha: 0,
      yPercent: -60,
    });

    $gsap.set(paragraphs, {
      autoAlpha: 0,
      yPercent: 40,
    });

    $gsap.set(showcaseRef.value, {
      autoAlpha: 0,
      yPercent: 25,
    });

    const tl = $gsap.timeline({
      scrollTrigger: {
        trigger: sectionRef.value,
        start: "top center",
        end: "bottom center",
        toggleActions: "play none none reverse",
      },
    });

    if (sectionRef.value) {
      tl.to(sectionRef.value, {
        autoAlpha: 1,
        ease: "power3.out",
        duration: 0.7,
        clearProps: "transform",
      });
    }

    if (mainTitle.value) {
      tl.to(mainTitle.value, {
        autoAlpha: 1,
        yPercent: 0,
        ease: "expo.out",
        duration: 0.7,
        clearProps: "transform",
      });
    }

    if (paragraphs.length) {
      tl.to(
        paragraphs,
        {
          autoAlpha: 1,
          yPercent: 0,
          stagger: 0.15,
          ease: "expo.out",
          duration: 0.8,
          clearProps: "transform",
        },
        "-=0.4",
      );
    }

    if (showcaseRef.value) {
      tl.to(
        showcaseRef.value,
        {
          autoAlpha: 1,
          yPercent: 0,
          ease: "power3.out",
          duration: 0.85,
          clearProps: "transform",
        },
        "-=0.45",
      );
    }
  }, sectionRef.value);
};

watch(isPreloading, (loading) => {
  if (!loading) {
    setupAnimation();
  }
});

onMounted(async () => {
  const paragraphs = textItemsRef.value?.querySelectorAll("p") ?? [];
  if (!prefersReducedMotion()) {
    $gsap.set(
      [sectionRef.value, mainTitle.value, ...paragraphs, showcaseRef.value],
      {
        autoAlpha: 0,
      },
    );
  }

  await nextTick();
  await document.fonts.ready;

  if (!isPreloading.value) {
    setupAnimation();
  }
});

onUnmounted(() => {
  ctx?.revert();
});
</script>

<template>
  <section
    ref="sectionRef"
    class="w-11/12 md:w-9/10 max-w-6xl mx-auto p-6 md:p-12 bg-honey-dark/20 border border-honey/20 rounded-2xl shadow-2xl will-change-transform"
  >
    <h3
      ref="mainTitle"
      class="text-center text-honey-glow text-2xl md:text-3xl font-bold mb-8 will-change-transform"
    >
      Crafted with Passion & Code
    </h3>

    <div class="grid grid-cols-1 md:grid-cols-2 gap-8 md:gap-12 items-center">
      <!-- Left Col: Text & Brand Story -->
      <div
        ref="textItemsRef"
        class="flex flex-col gap-4 text-justify text-cream/80 leading-relaxed"
      >
        <p class="text-base md:text-lg will-change-transform">
          <strong class="text-honey">GoldenComb</strong> is a self-initiated
          concept project, not a commercial honey brand. It was crafted by
          <strong class="text-honey">devheshmati</strong> as a high-end
          design-and-development case study to explore a complete digital brand
          experience.
        </p>
        <p class="text-sm md:text-base text-amber-50/70 will-change-transform">
          From the conceptual brand direction and warm amber visual system to
          fluid micro-interactions and robust front-end implementation using
          <span class="text-honey-light font-medium"
            >Nuxt, Tailwind CSS, and GSAP</span
          >
          — every detail was built to demonstrate how design aesthetics and
          technical precision merge into a seamless web experience.
        </p>
      </div>

      <!-- Right Col: Image Showcase -->
      <div
        ref="showcaseRef"
        class="relative overflow-hidden rounded-xl border border-honey/30 shadow-lg group will-change-transform"
      >
        <NuxtImg
          src="/images/Coding_on_laptop_with_text_512.webp"
          alt="a person coding on laptop representing devheshmati workflow"
          class="w-full h-[320px] md:h-[400px] object-cover transform group-hover:scale-105 transition-transform duration-500"
          loading="lazy"
        />
        <div
          class="absolute inset-0 bg-gradient-to-t from-black/60 via-transparent to-transparent flex items-end p-4"
        >
          <span
            class="text-honey-light text-xs md:text-sm font-mono tracking-wider"
          >
            // Developed by devheshmati
          </span>
        </div>
      </div>
    </div>
  </section>
</template>
