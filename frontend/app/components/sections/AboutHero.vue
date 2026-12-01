<script setup lang="ts">
import { ref, onMounted, onUnmounted, watch } from "vue";

const sectionRef = ref<HTMLElement | null>(null);
const miniTitle = ref<HTMLElement | null>(null);
const mainTitle = ref<HTMLElement | null>(null);
const mainText = ref<HTMLElement | null>(null);

const { $gsap, $SplitText, $ScrollTrigger } = useNuxtApp();
const { isPreloading } = useUI();

let initCtx: ReturnType<typeof $gsap.context> | undefined;
let playCtx: ReturnType<typeof $gsap.context> | undefined;
let splitMainTitle: ReturnType<typeof $SplitText.create> | undefined;
let splitMainText: ReturnType<typeof $SplitText.create> | undefined;

const prefersReducedMotion = () =>
  typeof window !== "undefined" &&
  window.matchMedia("(prefers-reduced-motion: reduce)").matches;

const showEverythingImmediately = () => {
  $gsap.set(
    [
      splitMainTitle?.lines ?? [],
      miniTitle.value,
      splitMainText,
      sectionRef.value,
    ],
    {
      autoAlpha: 1,
      xPercent: 0,
      yPercent: 0,
    },
  );
};

const applyInitialState = () => {
  initCtx?.revert();
  initCtx = $gsap.context(() => {
    $gsap.set(sectionRef.value, {
      autoAlpha: 0,
    });

    $gsap.set(miniTitle.value, {
      autoAlpha: 0,
      yPercent: -100,
    });

    $gsap.set([splitMainTitle?.lines ?? [], splitMainText?.lines ?? []], {
      autoAlpha: 0,
      yPercent: 100,
    });
  }, sectionRef.value);
};

const playAnimation = () => {
  if (!sectionRef.value) return;

  if (prefersReducedMotion()) {
    playCtx?.revert();
    initCtx?.revert();
    showEverythingImmediately();
    return;
  }

  playCtx?.revert();
  applyInitialState();

  playCtx = $gsap.context(() => {
    const tl = $gsap.timeline();

    if (sectionRef.value) {
      tl.to(sectionRef.value, {
        autoAlpha: 1,
        ease: "power3.out",
        duration: 0.75,
      });
    }

    if (miniTitle.value) {
      tl.to(miniTitle.value, {
        autoAlpha: 1,
        yPercent: 0,
        ease: "expo.out",
        duration: 0.7,
      });
    }

    if (splitMainTitle.lines.length && splitMainText.lines.length) {
      tl.to(
        [splitMainTitle.lines, splitMainText.lines],
        {
          stagger: {
            each: 0.2,
          },
          autoAlpha: 1,
          yPercent: 0,
          ease: "expo.out",
          duration: 1,
        },
        "-=0.35",
      );
    }
  }, sectionRef.value);
};

watch(isPreloading, (loading) => {
  if (!loading) playAnimation();
});

onMounted(async () => {
  await nextTick();
  await document.fonts.ready;

  console.log(mainTitle.value, mainText.value);

  if (mainTitle.value) {
    splitMainTitle = $SplitText.create(mainTitle.value, {
      type: "lines",
      mask: "lines",
    });
  }

  if (mainText.value) {
    splitMainText = $SplitText.create(mainText.value, {
      type: "lines",
      mask: "lines",
    });
  }

  applyInitialState();
  if (!isPreloading.value) playAnimation();
});

onUnmounted(() => {
  playCtx?.revert();
  initCtx?.revert();
  splitMainTitle?.revert();
  splitMainText?.revert();
});
</script>

<template>
  <section
    ref="sectionRef"
    class="relative flex flex-col justify-center items-center"
  >
    <NuxtImg
      src="/images/Beekeeper_standing_between_hives_512.webp"
      alt="happy female beekeeper standing between hives"
      class="h-screen w-full object-cover brightness-40"
      loading="lazy"
    />

    <div
      class="absolute z-50 left-6 md:left-12 top-1/3 flex flex-col gap-5 max-w-2xl"
    >
      <h3
        ref="miniTitle"
        class="text-2xl text-honey-light uppercase tracking-wider"
      >
        About Us
      </h3>
      <div ref="mainTitle">
        <NuxtLink
          to="/"
          class="flex flex-col text-3xl md:text-5xl text-honey uppercase opacity-90 hover:opacity-100 hover:drop-shadow-[0_0_12px_theme(colors.honey)] cursor-pointer transition-all duration-300"
        >
          <div>Golden Comb</div>
          <div class="text-honey-glow">Bee Farm</div>
        </NuxtLink>
      </div>

      <p
        ref="mainText"
        class="text-sm md:text-lg leading-relaxed text-amber-50/90"
      >
        A concept landing page for a raw honey brand, designed and built as an
        independent portfolio project to explore brand storytelling, motion, and
        front-end craft.
      </p>
    </div>
  </section>
</template>
