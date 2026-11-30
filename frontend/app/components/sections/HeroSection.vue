<script setup lang="ts">
import { ref, watch, onMounted, onUnmounted } from "vue";

const { $gsap, $SplitText } = useNuxtApp();
const { isPreloading } = useUI();
const title = ref<HTMLElement | null>(null);
const miniText = ref<HTMLElement | null>(null);
const mainText = ref<HTMLElement | null>(null);
const contactButton = ref<HTMLElement | null>(null);
const socialMiniImageFrame = ref<HTMLElement | null>(null);
const socialMiniText = ref<HTMLElement | null>(null);
const socialMiniRate = ref<HTMLElement | null>(null);
const socialFrame = ref<HTMLElement | null>(null);
const jarImage = ref<HTMLElement | null>(null);
const miniReportFrame = ref<HTMLElement | null>(null);
const scrollText = ref<HTMLElement | null>(null);
const scrollIcon = ref<HTMLElement | null>(null);
const sectionRef = ref<HTMLElement | null>(null);

let playCtx: ReturnType<typeof $gsap.context> | undefined;
let initCtx: ReturnType<typeof $gsap.context> | undefined;
let splitTitle: ReturnType<typeof $SplitText.create> | undefined;
let splitMiniText: ReturnType<typeof $SplitText.create> | undefined;
let splitMainText: ReturnType<typeof $SplitText.create> | undefined;
let splitSocialMiniText: ReturnType<typeof $SplitText.create> | undefined;
let miniReportNums: NodeListOf<Element> | undefined;
let miniReportTexts: NodeListOf<Element> | undefined;

const prefersReducedMotion = () =>
  typeof window !== "undefined" &&
  window.matchMedia("(prefers-reduced-motion: reduce)").matches;

const applyInitialState = () => {
  initCtx?.revert();
  initCtx = $gsap.context(() => {
    $gsap.set(
      [
        splitTitle?.lines ?? [],
        splitMiniText?.lines ?? [],
        splitMainText?.lines ?? [],
        splitSocialMiniText?.lines ?? [],
        miniReportTexts ?? [],
        scrollText.value,
      ],
      {
        autoAlpha: 0,
        yPercent: 100,
      },
    );

    $gsap.set([miniText.value, contactButton.value], {
      autoAlpha: 0,
    });

    $gsap.set(socialMiniImageFrame.value, {
      autoAlpha: 0,
      xPercent: -20,
    });

    $gsap.set(socialMiniRate.value, {
      yPercent: -20,
      autoAlpha: 0,
    });

    $gsap.set(socialFrame.value, {
      autoAlpha: 0,
    });

    $gsap.set(jarImage.value, {
      autoAlpha: 0,
      xPercent: 10,
    });

    $gsap.set(miniReportNums ?? [], {
      autoAlpha: 0,
      xPercent: 20,
    });

    $gsap.set(scrollIcon.value, {
      autoAlpha: 0,
    });
  }, sectionRef.value);
};

/** Reduced-motion path: reveal everything instantly. */
const showEverythingImmediately = () => {
  $gsap.set(
    [
      splitTitle?.lines ?? [],
      splitMiniText?.lines ?? [],
      splitMainText?.lines ?? [],
      splitSocialMiniText?.lines ?? [],
      miniText.value,
      contactButton.value,
      socialMiniImageFrame.value,
      socialMiniRate.value,
      socialFrame.value,
      jarImage.value,
      miniReportNums ?? [],
      miniReportTexts ?? [],
      scrollText.value,
      scrollIcon.value,
    ],
    { autoAlpha: 1, xPercent: 0, yPercent: 0 },
  );
};

const playAnimation = () => {
  if (prefersReducedMotion()) {
    playCtx?.revert();
    initCtx?.revert();
    showEverythingImmediately();
    return;
  }

  playCtx?.revert();
  applyInitialState();

  playCtx = $gsap.context(() => {
    const tl = $gsap.timeline({
      defaults: {
        ease: "power3.out",
        duration: 0.65,
      },
    });

    tl
      // ۱. متن کوچک اولیه و خطوط Split آن با کمی هم‌پوشانی
      .to(miniText.value, {
        autoAlpha: 1,
        duration: 0.5,
      })
      .to(
        splitMiniText?.lines ?? [],
        {
          autoAlpha: 1,
          yPercent: 0,
          duration: 0.6,
          stagger: 0.06,
          ease: "expo.out",
        },
        "-=0.35",
      )

      // ۲. عنوان اصلی و متن اصلی
      .to(
        [splitTitle?.lines ?? [], splitMainText?.lines ?? []],
        {
          autoAlpha: 1,
          yPercent: 0,
          duration: 0.75,
          stagger: {
            each: 0.08,
          },
          ease: "expo.out",
        },
        "-=0.35",
      )

      // ۳. دکمه تماس و باکس شبکه‌های اجتماعی تقریباً هم‌زمان
      .to(
        contactButton.value,
        {
          autoAlpha: 1,
          duration: 0.55,
        },
        "-=0.45",
      )
      .to(
        socialFrame.value,
        {
          autoAlpha: 1,
          duration: 0.6,
        },
        "<0.1",
      )

      // ۴. جزئیات داخل بخش Social به صورت هماهنگ و سریع
      .to(
        splitSocialMiniText?.lines ?? [],
        {
          autoAlpha: 1,
          yPercent: 0,
          duration: 0.55,
          stagger: 0.05,
        },
        "-=0.35",
      )
      .to(
        socialMiniRate.value,
        {
          autoAlpha: 1,
          yPercent: 0,
          duration: 0.55,
        },
        "-=0.35",
      )
      .to(
        socialMiniImageFrame.value,
        {
          autoAlpha: 1,
          xPercent: 0,
          duration: 0.65,
        },
        "<",
      )

      // ۵. تصویر jar و گزارش‌ها با ریتم منظم و بدون مکث طولانی
      .to(
        jarImage.value,
        {
          autoAlpha: 1,
          xPercent: 0,
          duration: 0.75,
        },
        "-=0.4",
      )
      .to(
        miniReportNums ?? [],
        {
          autoAlpha: 1,
          xPercent: 0,
          duration: 0.6,
          stagger: {
            each: 0.08,
          },
        },
        "-=0.45",
      )
      .to(
        miniReportTexts ?? [],
        {
          autoAlpha: 1,
          yPercent: 0,
          duration: 0.75,
          stagger: {
            each: 0.12,
          },
          ease: "expo.out",
        },
        "<0.1",
      )

      // ۶. راهنمای اسکرول در انتهای ورود کل سکشن
      .to(
        scrollText.value,
        {
          yPercent: 0,
          autoAlpha: 1,
          duration: 0.5,
        },
        "-=0.35",
      )
      .to(
        scrollIcon.value,
        {
          autoAlpha: 1,
          duration: 0.5,
        },
        "<0.1",
      );
  }, sectionRef.value);
};

onMounted(() => {
  if (
    !title.value ||
    !miniText.value ||
    !mainText.value ||
    !contactButton.value ||
    !socialMiniText.value ||
    !miniReportFrame.value ||
    !scrollText.value ||
    !scrollIcon.value
  ) {
    return;
  }

  miniReportNums = miniReportFrame.value.querySelectorAll(".mini-report-num");
  miniReportTexts = miniReportFrame.value.querySelectorAll(".mini-report-text");

  splitTitle = $SplitText.create(title.value, {
    type: "lines",
    mask: "lines",
  });

  splitMiniText = $SplitText.create(miniText.value, {
    type: "lines",
    mask: "lines",
  });

  splitMainText = $SplitText.create(mainText.value, {
    type: "lines",
    mask: "lines",
  });

  splitSocialMiniText = $SplitText.create(socialMiniText.value, {
    type: "lines",
    mask: "lines",
  });

  applyInitialState();

  if (!isPreloading.value) {
    playAnimation();
  }
});

watch(isPreloading, (loading) => {
  if (!loading) playAnimation();
});

onUnmounted(() => {
  playCtx?.revert();
  initCtx?.revert();
  splitTitle?.revert();
  splitMiniText?.revert();
  splitMainText?.revert();
  splitSocialMiniText?.revert();
});
</script>

<template>
  <section
    ref="sectionRef"
    class="relative min-h-screen bg-hive-dark overflow-hidden flex flex-col justify-between font-primary text-honey-light select-none px-6 sm:px-10 lg:px-16 py-10 pb-6 lg:pb-20"
  >
    <!-- Ambient Background Glows -->
    <div
      class="pointer-events-none absolute -top-32 -left-32 h-96 w-96 rounded-full bg-honey/10 blur-3xl"
    ></div>
    <div
      class="pointer-events-none absolute top-1/2 left-1/2 -translate-x-1/2 -translate-y-1/2 h-[32rem] w-[32rem] rounded-full bg-honey/15 blur-[120px]"
    ></div>

    <!-- Main 12-Column Hero Grid -->
    <div
      class="relative z-10 my-auto max-w-7xl w-full mx-auto grid grid-cols-1 lg:grid-cols-12 gap-12 lg:gap-8 pt-10 lg:pt-15"
    >
      <!-- Left Column: Brand Story, Social Proof & CTA (6 Cols on mobile/tablet, 6 Cols in current grid) -->
      <div class="col-span-6 flex flex-col items-start gap-6">
        <div
          ref="miniText"
          class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-badge bg-forest/20 border border-forest/40 text-forest-light text-xs font-semibold tracking-wide"
        >
          <span
            class="h-2 w-2 rounded-full bg-forest-light animate-pulse"
          ></span>
          100% Raw & Unfiltered Harvest
        </div>

        <h1
          ref="title"
          class="text-4xl sm:text-5xl xl:text-6xl font-extrabold tracking-tight text-white leading-[1.1]"
        >
          Pure Liquid Gold,
          <span class="text-honey block mt-1">Straight From Nature</span>
        </h1>

        <p
          ref="mainText"
          class="text-honey-light/75 text-base sm:text-lg leading-relaxed max-w-md"
        >
          Discover the purest, most delicious honey carefully harvested to
          preserve rich flavor, natural enzymes, and authentic health benefits.
        </p>

        <!-- Primary & Secondary Actions -->
        <div
          ref="contactButton"
          class="flex flex-wrap items-center gap-4 pt-2 w-full sm:w-auto"
        >
          <NuxtLink
            to="/contact"
            class="w-full sm:w-auto text-center bg-honey hover:bg-honey-dark text-hive-dark font-bold px-8 py-4 rounded-btn transition-all duration-300 shadow-honey hover:shadow-glow hover:-translate-y-0.5 cursor-pointer"
          >
            Contact Us
          </NuxtLink>
        </div>

        <!-- Consumer Social Proof -->
        <div
          ref="socialFrame"
          class="flex items-center gap-4 pt-4 border-t border-hive-card w-full max-w-sm"
        >
          <div
            ref="socialMiniImageFrame"
            class="flex -space-x-2.5 overflow-hidden"
          >
            <NuxtImg
              class="inline-block h-10 w-10 rounded-badge ring-2 ring-hive-dark object-cover"
              src="/images/profile/man-1.webp"
              alt="Satisfied customer"
              loading="lazy"
            />
            <NuxtImg
              class="inline-block h-10 w-10 rounded-badge ring-2 ring-hive-dark object-cover"
              src="/images/profile/women-1.webp"
              alt="Satisfied customer"
              loading="lazy"
            />
            <NuxtImg
              class="inline-block h-10 w-10 rounded-badge ring-2 ring-hive-dark object-cover"
              src="/images/profile/women-2.webp"
              alt="Satisfied customer"
              loading="lazy"
            />
          </div>
          <div class="flex flex-col">
            <div ref="socialMiniRate" class="flex items-center gap-1.5">
              <span class="font-bold text-white text-base">125K+</span>
              <span class="text-pollen text-xs">★★★★★</span>
            </div>
            <span ref="socialMiniText" class="text-muted text-xs font-medium"
              >Satisfied Consumers Worldwide</span
            >
          </div>
        </div>
      </div>

      <!-- Center Column: Hero Product Showcase -->
      <div
        class="absolute md:left-3/5 lg:left-1/2 top-1/2 -translate-y-1/2 hidden md:block lg:col-span-4 flex justify-center items-center my-4 lg:my-0"
      >
        <!-- Decorative Showcase Frame -->
        <div
          ref="jarImage"
          class="relative w-72 sm:w-80 lg:w-full max-w-sm aspect-[4/5] rounded-showcase flex items-center justify-center p-6 group"
        >
          <NuxtImg
            src="/images/honey_jar2.webp"
            alt="Golden Comb Honey Jar"
            class="z-10 w-full h-fit"
            :img-attrs="{
              class:
                'max-h-[340px] sm:max-h-[380px] w-auto object-contain drop-shadow-[0_25px_35px_rgba(0,0,0,0.75)]',
            }"
            sizes="sm:320px md:380px lg:400px"
          />
        </div>
      </div>

      <!-- Right Column: Key Metrics -->
      <div
        ref="miniReportFrame"
        class="col-span-6 grid grid-cols-3 lg:grid-cols-1 gap-3 sm:gap-5"
      >
        <div class="flex flex-col items-center lg:items-end text-center">
          <span
            class="mini-report-num text-honey text-2xl md:text-5xl font-black tracking-tight"
            >4K+</span
          >
          <span
            class="mini-report-text text-muted text-xs sm:text-sm font-medium mt-1"
            >Satisfied Clients</span
          >
        </div>

        <div class="flex flex-col items-center lg:items-end text-center">
          <span
            class="mini-report-num text-honey text-2xl lg:text-5xl font-black tracking-tight"
            >5K+</span
          >
          <span
            class="mini-report-text text-muted text-xs sm:text-sm font-medium mt-1"
            >Successful Sales</span
          >
        </div>

        <div class="flex flex-col items-center lg:items-end text-center">
          <span
            class="mini-report-num text-honey text-2xl lg:text-5xl font-black tracking-tight"
            >20+</span
          >
          <span
            class="mini-report-text text-muted text-xs sm:text-sm font-medium mt-1"
            >Unique Products</span
          >
        </div>
      </div>
    </div>

    <!-- Bottom Scroll Indicator -->
    <div
      class="relative lg:absolute lg:left-1/2 lg:-translate-x-1/2 bottom-2 lg:bottom-8 z-10 mt-10 lg:mt-0 flex flex-col items-center gap-2 text-[11px] font-semibold text-honey-glow/70 tracking-[0.2em] uppercase"
    >
      <span ref="scrollText">Scroll to explore</span>
      <div
        ref="scrollIcon"
        class="w-5 h-8 rounded-badge border-2 border-honey/40 flex justify-center pt-1.5"
      >
        <div class="w-1 h-2 bg-honey rounded-badge animate-bounce"></div>
      </div>
    </div>
  </section>
</template>
