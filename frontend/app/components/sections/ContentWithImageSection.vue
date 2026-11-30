<script setup lang="ts">
import { ref, onMounted, onUnmounted, nextTick, watch } from "vue";

const sectionRef = ref<HTMLElement | null>(null);
const title = ref<HTMLElement | null>(null);
const contentEl = ref<HTMLElement | null>(null);
const mainImg = ref<HTMLElement | null>(null);

const { $gsap, $SplitText, $ScrollTrigger } = useNuxtApp();
const { isPreloading } = useUI();

let initCtx: ReturnType<typeof $gsap.context> | undefined;
let playCtx: ReturnType<typeof $gsap.context> | undefined;
let splitContent: ReturnType<typeof $SplitText.create> | undefined;

type ImagePose = "left" | "right";

const props = withDefaults(
  defineProps<{
    imageUrl?: string;
    imageAlt?: string;
    header?: string;
    content?: string;
    imagePose?: ImagePose;
  }>(),
  {
    imagePose: "right",
    imageAlt: "",
  },
);

const prefersReducedMotion = () =>
  typeof window !== "undefined" &&
  window.matchMedia("(prefers-reduced-motion: reduce)").matches;

const showEverythingImmediately = () => {
  $gsap.set(
    [splitContent?.lines ?? [], title.value, contentEl.value, mainImg.value],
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
    if (title.value) {
      $gsap.set(title.value, {
        autoAlpha: 0,
        yPercent: -100,
      });
    }

    if (splitContent?.lines?.length) {
      $gsap.set(splitContent.lines, {
        autoAlpha: 0,
        yPercent: 100,
      });
    } else if (contentEl.value) {
      $gsap.set(contentEl.value, {
        autoAlpha: 0,
        yPercent: 30,
      });
    }

    if (mainImg.value) {
      $gsap.set(mainImg.value, {
        autoAlpha: 0,
        scale: 1.2,
        filter: "blur(10px)",
      });
    }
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

  const contentTargets = splitContent?.lines?.length
    ? splitContent.lines
    : contentEl.value;

  playCtx = $gsap.context(() => {
    const tl = $gsap.timeline({
      scrollTrigger: {
        trigger: sectionRef.value,
        start: "top center",
        end: "top center",
        toggleActions: "play none resume reverse",
      },
    });

    if (title.value) {
      tl.to(title.value, {
        autoAlpha: 1,
        yPercent: 0,
        ease: "expo.out",
        duration: 0.7,
      });
    }

    if (contentTargets) {
      tl.to(
        contentTargets,
        {
          stagger: {
            each: 0.12,
          },
          autoAlpha: 1,
          yPercent: 0,
          ease: "expo.out",
          duration: 0.6,
        },
        title.value ? "-=0.35" : 0,
      );
    }

    if (mainImg.value) {
      tl.to(
        mainImg.value,
        {
          autoAlpha: 1,
          filter: "blur(0px)",
          scale: 1,
          ease: "power3.out",
          duration: 0.75,
        },
        "-=0.3",
      );
    }
  }, sectionRef.value);
};

onMounted(async () => {
  await nextTick();
  await document.fonts.ready; // ← این خط حیاتیه

  if (contentEl.value && props.content?.trim()) {
    splitContent = $SplitText.create(contentEl.value, {
      type: "lines",
      mask: "lines",
    });
  }

  if (!isPreloading.value) playAnimation();
});

watch(isPreloading, (loading) => {
  if (!loading) playAnimation();
});

onUnmounted(() => {
  playCtx?.revert();
  initCtx?.revert();
  splitContent?.revert();
});
</script>

<template>
  <section
    ref="sectionRef"
    class="relative grid grid-cols-1 lg:grid-cols-2 items-center gap-8 lg:gap-12 font-primary bg-cream min-h-[auto] lg:min-h-screen px-6 py-16 sm:px-10 md:py-20 lg:px-16 overflow-hidden"
  >
    <!-- Text column -->
    <div
      class="relative flex flex-col justify-center items-center lg:items-start order-2 lg:order-none"
    >
      <div
        class="flex w-full max-w-lg flex-col gap-4 sm:gap-5 text-center lg:text-left"
      >
        <h3
          ref="title"
          class="text-2xl sm:text-3xl lg:text-4xl font-bold uppercase leading-tight text-main tracking-tight"
        >
          {{ props.header }}
        </h3>

        <p
          ref="contentEl"
          class="text-sm sm:text-base leading-relaxed text-muted text-left sm:text-justify"
        >
          {{ props.content }}
        </p>
      </div>
    </div>

    <!-- Image column -->
    <div
      ref="mainImg"
      :class="[
        'relative flex items-center justify-center order-1',
        imagePose === 'left' ? 'lg:order-first' : 'lg:order-last',
      ]"
    >
      <NuxtImg
        :src="props.imageUrl"
        :alt="props.imageAlt"
        loading="lazy"
        class="max-h-[360px] sm:max-h-[440px] lg:max-h-[70vh] object-contain md:object-cover md:rounded-showcase w-full md:w-1/2"
      />
    </div>
  </section>
</template>
