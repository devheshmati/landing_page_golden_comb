<script setup lang="ts">
import { ref, onMounted, onUnmounted, watch, nextTick } from "vue";

const sectionRef = ref<HTMLElement | null>(null);
const mainTitle = ref<HTMLElement | null>(null);
const mainText = ref<HTMLElement | null>(null);
const linksFrame = ref<HTMLElement | null>(null);
const contactButton = ref<HTMLElement | null>(null);

const { $gsap } = useNuxtApp();
const { isPreloading } = useUI();

let ctx: ReturnType<typeof $gsap.context> | undefined;

const prefersReducedMotion = () =>
  typeof window !== "undefined" &&
  window.matchMedia("(prefers-reduced-motion: reduce)").matches;

const showImmediately = () => {
  if (!sectionRef.value) return;
  const linkBoxes = linksFrame.value?.querySelectorAll(".link-item") ?? [];

  $gsap.set(
    [
      sectionRef.value,
      mainTitle.value,
      mainText.value,
      ...linkBoxes,
      contactButton.value,
    ],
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

  const linkBoxes = linksFrame.value?.querySelectorAll(".link-item") ?? [];

  ctx = $gsap.context(() => {
    $gsap.set(mainTitle.value, {
      autoAlpha: 0,
      yPercent: -60,
    });

    $gsap.set([mainText.value, contactButton.value], {
      autoAlpha: 0,
      yPercent: 60,
    });

    $gsap.set(linkBoxes, {
      autoAlpha: 0,
      yPercent: 25,
    });

    const tl = $gsap.timeline({
      scrollTrigger: {
        trigger: sectionRef.value,
        start: "top 80%",
        end: "bottom 20%",
        toggleActions: "play none none reverse",
      },
    });

    if (mainTitle.value) {
      tl.to(mainTitle.value, {
        autoAlpha: 1,
        yPercent: 0,
        ease: "expo.out",
        duration: 0.7,
        clearProps: "transform",
      });
    }

    if (mainText.value) {
      tl.to(
        mainText.value,
        {
          autoAlpha: 1,
          yPercent: 0,
          ease: "expo.out",
          duration: 0.8,
          clearProps: "transform",
        },
        "-=0.45",
      );
    }

    if (linkBoxes.length) {
      tl.to(
        linkBoxes,
        {
          autoAlpha: 1,
          yPercent: 0,
          stagger: 0.15,
          ease: "power3.out",
          duration: 0.8,
          clearProps: "transform",
        },
        "-=0.4",
      );
    }

    if (contactButton.value) {
      tl.to(
        contactButton.value,
        {
          autoAlpha: 1,
          yPercent: 0,
          ease: "power3.out",
          duration: 0.8,
          clearProps: "transform",
        },
        "-=0.4",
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
  const linkBoxes = linksFrame.value?.querySelectorAll(".link-item") ?? [];
  if (!prefersReducedMotion()) {
    $gsap.set(
      [mainTitle.value, mainText.value, ...linkBoxes, contactButton.value],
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
    class="w-11/12 md:w-9/10 max-w-4xl mx-auto text-center flex flex-col gap-8"
  >
    <div class="flex flex-col gap-2">
      <h3
        ref="mainTitle"
        class="text-2xl md:text-3xl text-honey-glow font-bold will-change-transform"
      >
        Connect & Explore
      </h3>
      <p
        ref="mainText"
        class="text-sm md:text-base text-amber-50/70 will-change-transform"
      >
        Interested in the code, or want to collaborate? Get in touch with me
        through the links below.
      </p>
    </div>

    <!-- Links Grid -->
    <div
      ref="linksFrame"
      class="grid grid-cols-1 sm:grid-cols-2 md:grid-cols-3 gap-4"
    >
      <!-- GitHub Profile -->
      <a
        href="https://github.com/devheshmati"
        target="_blank"
        rel="noopener noreferrer"
        class="link-item will-change-transform flex items-center gap-4 p-4 rounded-xl bg-honey-dark/20 border border-honey/20 hover:border-honey hover:bg-zinc-800 transition-colors duration-300 group"
      >
        <div
          class="p-3 rounded-lg bg-honey/10 text-honey group-hover:scale-110 transition-transform duration-200"
        >
          <svg class="w-6 h-6" fill="currentColor" viewBox="0 0 24 24">
            <path
              fill-rule="evenodd"
              clip-rule="evenodd"
              d="M12 2C6.477 2 2 6.484 2 12.017c0 4.425 2.865 8.18 6.839 9.504.5.092.682-.217.682-.483 0-.237-.008-.868-.013-1.703-2.782.605-3.369-1.343-3.369-1.343-.454-1.158-1.11-1.466-1.11-1.466-.908-.62.069-.608.069-.608 1.003.07 1.53 1.032 1.53 1.032.892 1.53 2.341 1.088 2.91.832.092-.647.35-1.088.636-1.338-2.22-.253-4.555-1.113-4.555-4.951 0-1.093.39-1.988 1.029-2.688-.103-.253-.446-1.272.098-2.65 0 0 .84-.27 2.75 1.026A9.564 9.564 0 0112 6.844c.85.004 1.705.115 2.504.337 1.909-1.296 2.747-1.027 2.747-1.027.546 1.379.202 2.398.1 2.651.64.7 1.028 1.595 1.028 2.688 0 3.848-2.339 4.695-4.566 4.943.359.309.678.92.678 1.855 0 1.338-.012 2.419-.012 2.747 0 .268.18.58.688.482A10.019 10.019 0 0022 12.017C22 6.484 17.522 2 12 2z"
            />
          </svg>
        </div>
        <div class="text-left">
          <div class="text-sm font-bold text-amber-50">GitHub</div>
          <div class="text-xs text-amber-50/60 truncate">devheshmati</div>
        </div>
      </a>

      <!-- Repository Link -->
      <a
        href="https://github.com/devheshmati/landing_page_golden_comb"
        target="_blank"
        rel="noopener noreferrer"
        class="link-item will-change-transform flex items-center gap-4 p-4 rounded-xl bg-honey-dark/20 border border-honey/20 hover:border-honey hover:bg-zinc-800 transition-colors duration-300 group"
      >
        <div
          class="p-3 rounded-lg bg-honey/10 text-honey group-hover:scale-110 transition-transform duration-200"
        >
          <svg
            class="w-6 h-6"
            fill="none"
            stroke="currentColor"
            stroke-width="2"
            viewBox="0 0 24 24"
          >
            <path
              stroke-linecap="round"
              stroke-linejoin="round"
              d="M10 20l4-16m4 4l4 4-4 4M6 16l-4-4 4-4"
            />
          </svg>
        </div>
        <div class="text-left">
          <div class="text-sm font-bold text-amber-50">Source Code</div>
          <div class="text-xs text-amber-50/60 truncate">
            landing_page_golden_comb
          </div>
        </div>
      </a>

      <!-- LinkedIn Profile -->
      <a
        href="https://www.linkedin.com/in/devheshmati/"
        target="_blank"
        rel="noopener noreferrer"
        class="link-item will-change-transform flex items-center gap-4 p-4 rounded-xl bg-honey-dark/20 border border-honey/20 hover:border-honey hover:bg-zinc-800 transition-colors duration-300 group"
      >
        <div
          class="p-3 rounded-lg bg-honey/10 text-honey group-hover:scale-110 transition-transform duration-200"
        >
          <svg class="w-6 h-6" fill="currentColor" viewBox="0 0 24 24">
            <path
              d="M19 3a2 2 0 0 1 2 2v14a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2V5a2 2 0 0 1 2-2h14m-.5 15.5v-5.3a3.26 3.26 0 0 0-3.26-3.26c-.85 0-1.84.52-2.28 1.3v-1.11h-2.79v8.37h2.79v-4.93c0-.77.62-1.4 1.39-1.4a1.4 1.4 0 0 1 1.4 1.4v4.93h2.75M6.88 8.56a1.68 1.68 0 0 0 1.68-1.68c0-.93-.75-1.69-1.68-1.69a1.69 1.69 0 0 0-1.69 1.69c0 .93.76 1.68 1.69 1.68m1.39 9.94v-8.37H5.5v8.37h2.77z"
            />
          </svg>
        </div>
        <div class="text-left">
          <div class="text-sm font-bold text-amber-50">LinkedIn</div>
          <div class="text-xs text-amber-50/60 truncate">in/devheshmati</div>
        </div>
      </a>
    </div>

    <!-- Email Direct Contact Button -->
    <div ref="contactButton" class="mt-2 will-change-transform">
      <NuxtLink
        to="/contact"
        class="inline-flex items-center gap-3 px-6 py-3 rounded-xl bg-honey text-black font-semibold hover:bg-honey-glow hover:shadow-[0_0_15px_theme(colors.honey)] transition-colors duration-300"
      >
        <svg
          class="w-5 h-5"
          fill="none"
          stroke="currentColor"
          stroke-width="2"
          viewBox="0 0 24 24"
        >
          <path
            stroke-linecap="round"
            stroke-linejoin="round"
            d="M3 8l7.89 5.26a2 2 0 002.22 0L21 8M5 19h14a2 2 0 002-2V7a2 2 0 00-2-2H5a2 2 0 00-2 2v10a2 2 0 002 2z"
          />
        </svg>
        <span>Contact</span>
      </NuxtLink>
    </div>
  </section>
</template>
