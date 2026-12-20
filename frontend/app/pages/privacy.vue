<script setup lang="ts">
definePageMeta({
  layout: "empty",
});

import { ref, onMounted, onUnmounted, watch, nextTick } from "vue";

const { $gsap, $SplitText, $ScrollTrigger } = useNuxtApp();
const { isPreloading } = useUI();

const sectionRef = ref<HTMLElement | null>(null);
const homeLink = ref<HTMLElement | null>(null);
const topText = ref<HTMLElement | null>(null);
const mainTitle = ref<HTMLElement | null>(null);
const dateEle = ref<HTMLElement | null>(null);
const subTitle1 = ref<HTMLElement | null>(null);
const subTitle2 = ref<HTMLElement | null>(null);
const subTitle3 = ref<HTMLElement | null>(null);
const subTitle4 = ref<HTMLElement | null>(null);
const subTitle5 = ref<HTMLElement | null>(null);
const subTitle6 = ref<HTMLElement | null>(null);
const subTitle7 = ref<HTMLElement | null>(null);
const subTitle8 = ref<HTMLElement | null>(null);
const subTitle9 = ref<HTMLElement | null>(null);
const subTitle10 = ref<HTMLElement | null>(null);
const subTitle11 = ref<HTMLElement | null>(null);
const subText1 = ref<HTMLElement | null>(null);
const subText2 = ref<HTMLElement | null>(null);
const subText3 = ref<HTMLElement | null>(null);
const subText4 = ref<HTMLElement | null>(null);
const subText5 = ref<HTMLElement | null>(null);
const subText6 = ref<HTMLElement | null>(null);
const subText7 = ref<HTMLElement | null>(null);
const subText8 = ref<HTMLElement | null>(null);
const subText9 = ref<HTMLElement | null>(null);
const subText10 = ref<HTMLElement | null>(null);
const subText11 = ref<HTMLElement | null>(null);

let initCtx: ReturnType<typeof $gsap.context> | undefined;
let playCtx: ReturnType<typeof $gsap.context> | undefined;

let splitTopText: ReturnType<typeof $SplitText.create> | undefined;
let splitSubText1: ReturnType<typeof $SplitText.create> | undefined;
let splitSubText2: ReturnType<typeof $SplitText.create> | undefined;
let splitSubText3: ReturnType<typeof $SplitText.create> | undefined;
let splitSubText4: ReturnType<typeof $SplitText.create> | undefined;
let splitSubText5: ReturnType<typeof $SplitText.create> | undefined;
let splitSubText6: ReturnType<typeof $SplitText.create> | undefined;
let splitSubText7: ReturnType<typeof $SplitText.create> | undefined;
let splitSubText8: ReturnType<typeof $SplitText.create> | undefined;
let splitSubText9: ReturnType<typeof $SplitText.create> | undefined;
let splitSubText10: ReturnType<typeof $SplitText.create> | undefined;
let splitSubText11: ReturnType<typeof $SplitText.create> | undefined;

const prefersReducedMotion = () =>
  typeof window !== "undefined" &&
  window.matchMedia("(prefers-reduced-motion: reduce)").matches;

const showEverythingImmediately = () => {
  $gsap.set(
    [
      homeLink.value,
      splitTopText?.lines ?? [],
      mainTitle.value,
      dateEle.value,
      subTitle1.value,
      subTitle2.value,
      subTitle3.value,
      subTitle4.value,
      subTitle5.value,
      subTitle6.value,
      subTitle7.value,
      subTitle8.value,
      subTitle9.value,
      subTitle10.value,
      subTitle11.value,
      splitSubText1?.lines ?? [],
      splitSubText2?.lines ?? [],
      splitSubText3?.lines ?? [],
      splitSubText4?.lines ?? [],
      splitSubText5?.lines ?? [],
      splitSubText6?.lines ?? [],
      splitSubText7?.lines ?? [],
      splitSubText8?.lines ?? [],
      splitSubText9?.lines ?? [],
      splitSubText10?.lines ?? [],
      splitSubText11?.lines ?? [],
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
    // create initial value of style as a object
    const style1 = { autoAlpha: 0, yPercent: 100 };
    const style2 = { autoAlpha: 0, xPercent: -10 };

    if (homeLink.value) {
      $gsap.set(homeLink.value, style2);
    }

    // top text
    if (topText.value) {
      $gsap.set(topText.value, {
        autoAlpha: 0,
      });
    }

    if (splitTopText.lines) {
      $gsap.set(splitTopText.lines, style1);
    }

    if (mainTitle.value) {
      $gsap.set(mainTitle.value, style1);
    }

    if (dateEle.value) {
      $gsap.set(dateEle.value, style1);
    }

    // subtitles
    const subTitles = [
      subTitle1,
      subTitle2,
      subTitle3,
      subTitle4,
      subTitle5,
      subTitle6,
      subTitle7,
      subTitle8,
      subTitle9,
      subTitle10,
      subTitle11,
    ];

    subTitles.forEach((subTitle) => {
      if (subTitle?.value) {
        $gsap.set(subTitle.value, style1);
      }
    });

    const splitSubTexts = [
      splitSubText1,
      splitSubText2,
      splitSubText3,
      splitSubText4,
      splitSubText5,
      splitSubText6,
      splitSubText7,
      splitSubText8,
      splitSubText9,
      splitSubText10,
      splitSubText11,
    ];

    splitSubTexts.forEach((item) => {
      if (item?.lines?.length) {
        $gsap.set(item.lines, style1);
      }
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

    if (topText.value && splitTopText.lines) {
      tl.to(topText.value, {
        autoAlpha: 1,
        ease: "power3.out",
        duration: 0.7,
      }).to(splitTopText.lines, {
        autoAlpha: 1,
        yPercent: 0,
        ease: "expo.out",
        stagger: {
          each: 0.2,
        },
      });
    }

    if (homeLink.value) {
      $gsap.to(homeLink.value, {
        autoAlpha: 1,
        xPercent: 0,
        ease: "expo.out",
        duration: 0.7,
      });
    }

    if (mainTitle.value) {
      $gsap.to(mainTitle.value, {
        delay: 0.5,
        autoAlpha: 1,
        yPercent: 0,
        ease: "power3.out",
        duration: 0.8,
      });
    }

    if (dateEle.value) {
      $gsap.to(dateEle.value, {
        delay: 0.5,
        autoAlpha: 1,
        yPercent: 0,
        ease: "power3.out",
        duration: 1.2,
      });
    }

    // subtitles
    const subTitles = [
      subTitle1,
      subTitle2,
      subTitle3,
      subTitle4,
      subTitle5,
      subTitle6,
      subTitle7,
      subTitle8,
      subTitle9,
      subTitle10,
      subTitle11,
    ];

    if (subTitles.length > 0 && subTitles.every(Boolean)) {
      subTitles.forEach((item) => {
        $gsap.to(item.value, {
          scrollTrigger: {
            trigger: item.value,
            start: "top 80%",
            end: "bottom 80%",
            toggleActions: "play none resume reverse",
          },
          autoAlpha: 1,
          yPercent: 0,
        });
      });
    }

    const splitSubTexts = [
      splitSubText1,
      splitSubText2,
      splitSubText3,
      splitSubText4,
      splitSubText5,
      splitSubText6,
      splitSubText7,
      splitSubText8,
      splitSubText9,
      splitSubText10,
      splitSubText11,
    ];

    if (splitSubTexts.length > 0 && splitSubTexts.every(Boolean)) {
      splitSubTexts.forEach((item) => {
        $gsap.to(item.lines, {
          scrollTrigger: {
            trigger: item.lines[0],
            start: "top 80%",
            end: "bottom 80%",
            toggleActions: "play none none reverse",
          },
          autoAlpha: 1,
          ease: "expo.out",
          yPercent: 0,
          stagger: {
            each: 0.2,
          },
        });
      });
    }
  }, sectionRef.value);
};

onMounted(async () => {
  await nextTick();
  await document.fonts.ready;

  if (topText.value) {
    splitTopText = $SplitText.create(topText.value, {
      type: "lines",
      mask: "lines",
    });
  }

  if (subText1.value) {
    splitSubText1 = $SplitText.create(subText1.value, {
      type: "lines",
      mask: "lines",
    });
  }

  if (subText2.value) {
    splitSubText2 = $SplitText.create(subText2.value, {
      type: "lines",
      mask: "lines",
    });
  }

  if (subText3.value) {
    splitSubText3 = $SplitText.create(subText3.value, {
      type: "lines",
      mask: "lines",
    });
  }

  if (subText4.value) {
    splitSubText4 = $SplitText.create(subText4.value, {
      type: "lines",
      mask: "lines",
    });
  }

  if (subText5.value) {
    splitSubText5 = $SplitText.create(subText5.value, {
      type: "lines",
      mask: "lines",
    });
  }

  if (subText6.value) {
    splitSubText6 = $SplitText.create(subText6.value, {
      type: "lines",
      mask: "lines",
    });
  }

  if (subText7.value) {
    splitSubText7 = $SplitText.create(subText7.value, {
      type: "lines",
      mask: "lines",
    });
  }

  if (subText8.value) {
    splitSubText8 = $SplitText.create(subText8.value, {
      type: "lines",
      mask: "lines",
    });
  }

  if (subText9.value) {
    splitSubText9 = $SplitText.create(subText9.value, {
      type: "lines",
      mask: "lines",
    });
  }

  if (subText10.value) {
    splitSubText10 = $SplitText.create(subText10.value, {
      type: "lines",
      mask: "lines",
    });
  }

  if (subText11.value) {
    splitSubText11 = $SplitText.create(subText11.value, {
      type: "lines",
      mask: "lines",
    });
  }

  applyInitialState();

  if (!isPreloading.value) playAnimation();
});

watch(isPreloading, (loading) => {
  if (!loading) playAnimation();
});

onUnmounted(() => {
  playCtx?.revert();
  initCtx?.revert();
  splitTopText?.revert();

  [
    splitSubText1,
    splitSubText2,
    splitSubText3,
    splitSubText4,
    splitSubText5,
    splitSubText6,
    splitSubText7,
    splitSubText8,
    splitSubText9,
    splitSubText10,
    splitSubText11,
  ].forEach((s) => s?.revert());
});
</script>

<template>
  <section
    ref="sectionRef"
    class="page min-h-screen w-full font-primary bg-hive-card text-cream px-5 py-10 sm:px-10 sm:py-14 md:px-16 lg:px-24 lg:py-20"
  >
    <div class="max-w-3xl mx-auto">
      <!-- Top Back Link -->
      <div ref="homeLink">
        <NuxtLink
          to="/"
          class="group inline-flex items-center gap-2 text-xs sm:text-sm font-semibold text-honey hover:text-honey-glow transition-colors duration-300"
        >
          <span
            aria-hidden="true"
            class="transition-transform duration-300 group-hover:-translate-x-1"
          >
            &larr;
          </span>
          <span>Return To Home</span>
        </NuxtLink>
      </div>

      <!-- Contact Notice Callout -->
      <div
        ref="topText"
        class="bg-hive-dark mt-4 p-5 sm:p-8 lg:p-10 flex flex-col gap-3 sm:gap-4 text-sm sm:text-base leading-relaxed text-cream/80 rounded-card border border-honey/15 shadow-card"
      >
        <p>
          For any questions, concerns, or requests related to this Privacy
          Policy or the handling of your information, please visit the
          <NuxtLink
            to="/contact"
            class="font-semibold text-honey hover:text-honey-glow underline underline-offset-4 transition-colors duration-300"
          >
            Contact page</NuxtLink
          >.
        </p>

        <p>
          Please do not send privacy-related requests to any other address
          displayed on this website. The Contact page is the designated channel
          for all privacy inquiries.
        </p>
      </div>

      <!-- Page Title -->
      <header class="mt-12 sm:mt-16 lg:mt-20 border-b border-white/10 pb-6">
        <h1
          ref="mainTitle"
          class="text-3xl sm:text-4xl lg:text-5xl font-extrabold tracking-tight text-white"
        >
          Privacy Policy
        </h1>
        <div
          ref="dateEle"
          class="mt-2.5 text-xs sm:text-sm text-muted flex flex-wrap items-center gap-1.5"
        >
          <span>Last updated:</span>
          <time datetime="2026-11-04" class="text-honey-light/80 font-medium">
            4 November 2026
          </time>
        </div>
      </header>

      <!-- Policy Sections -->
      <div
        class="divide-y divide-white/10 text-sm sm:text-base leading-relaxed text-cream/80"
      >
        <!-- Section 1 -->
        <section class="py-8 sm:py-10">
          <h2
            ref="subTitle1"
            class="font-bold text-lg sm:text-xl lg:text-2xl text-white"
          >
            Introduction: About This Website
          </h2>
          <div
            ref="subText1"
            class="mt-3 sm:mt-4 space-y-4 text-left sm:text-justify"
          >
            <p>
              Golden Comb is a demonstration website designed to represent a bee
              farm business. An independent portfolio project by
              <strong class="text-honey-glow font-semibold"
                >Reza Heshmati</strong
              >
              (online alias:
              <strong class="text-honey-glow font-semibold">devheshmati</strong
              >) for resume and professional showcase purposes.
            </p>
            <p>
              This website does not represent an active commercial enterprise.
              Any products, services, orders, or bookings displayed here are
              simulated for demonstration. No real commercial transactions are
              processed, and no personal data is collected for commercial gain.
            </p>
            <p>
              This Privacy Policy explains how information is handled when you
              browse this website, submit a contact form, or interact with any
              demonstration features. It applies only to this website and not to
              any third-party platforms linked from it.
            </p>
            <p>
              If you have questions about this policy or wish to exercise any
              privacy-related right, please use the Contact page to get in
              touch.
            </p>
          </div>
        </section>

        <!-- Section 2 -->
        <section class="py-8 sm:py-10">
          <h2
            ref="subTitle2"
            class="font-bold text-lg sm:text-xl lg:text-2xl text-white"
          >
            Information We Collect
          </h2>
          <div ref="subText2" class="mt-3 sm:mt-4 text-left sm:text-justify">
            <p>We may collect two types of information through this website:</p>

            <h3 class="text-honey-light font-bold text-base sm:text-lg mt-5">
              Information you voluntarily provide
            </h3>
            <ul class="list-disc pl-5 sm:pl-7 mt-2.5 space-y-2">
              <li>
                Your name, email address, and phone number when you submit the
                contact form.
              </li>
              <li>
                Your name, email address, phone number, and shipping address
                when you place a simulated order.
              </li>
              <li>
                Any message or special instructions you include in a contact
                form or order note.
              </li>
            </ul>

            <h3 class="text-honey-light font-bold text-base sm:text-lg mt-6">
              Information collected automatically
            </h3>
            <ul class="list-disc pl-5 sm:pl-7 mt-2.5 space-y-2">
              <li>
                Browser type, device type, operating system, and IP address.
              </li>
              <li>
                Pages visited, links clicked, and approximate time spent on the
                site (if analytics tools are used).
              </li>
            </ul>

            <h3 class="text-honey-light font-bold text-base sm:text-lg mt-6">
              Payment information
            </h3>
            <p class="mt-2">
              This website does not process real payments. If a checkout
              demonstration is included, payment fields are simulated and no
              real card numbers or bank details are stored or transmitted.
            </p>
          </div>
        </section>

        <!-- Section 3 -->
        <section class="py-8 sm:py-10">
          <h2
            ref="subTitle3"
            class="font-bold text-lg sm:text-xl lg:text-2xl text-white"
          >
            How We Use Your Information
          </h2>
          <div ref="subText3" class="mt-3 sm:mt-4 text-left sm:text-justify">
            <p>
              Information collected through this website is used only for the
              following purposes:
            </p>

            <ul class="list-disc pl-5 sm:pl-7 mt-2.5 space-y-2">
              <li>
                Responding to inquiries submitted through the contact form.
              </li>
              <li>Simulating order processing for demonstration purposes.</li>
              <li>
                Managing demonstration bookings for hive visits or workshops, if
                such a feature is included.
              </li>
              <li>
                Improving the website by understanding how visitors interact
                with its pages.
              </li>
              <li>
                Sending optional updates (such as a demonstration newsletter)
                only if you explicitly opt in.
              </li>
            </ul>

            <p class="mt-4">
              We do not use your information for automated decision-making,
              profiling, or targeted advertising.
            </p>
          </div>
        </section>

        <!-- Section 4 -->
        <section class="py-8 sm:py-10">
          <h2
            ref="subTitle4"
            class="font-bold text-lg sm:text-xl lg:text-2xl text-white"
          >
            Sharing Your Information
          </h2>
          <div ref="subText4" class="mt-3 sm:mt-4 text-left sm:text-justify">
            <p>
              We do not sell, rent, or trade your personal information.
              Information may be shared only in the following limited
              circumstances:
            </p>

            <ul class="list-disc pl-5 sm:pl-7 mt-2.5 space-y-2">
              <li>
                With service providers that support the operation of this
                website (for example, hosting providers, email delivery
                services, or privacy-friendly analytics tools), strictly for the
                purposes described in this policy.
              </li>
              <li>
                With competent authorities if required by applicable law or a
                valid legal request.
              </li>
            </ul>

            <p class="mt-4">
              Because this is a demonstration website, the scope of any
              third-party sharing is minimal and limited to what is necessary
              for the technical operation of the site.
            </p>
          </div>
        </section>

        <!-- Section 5 -->
        <section class="py-8 sm:py-10">
          <h2
            ref="subTitle5"
            class="font-bold text-lg sm:text-xl lg:text-2xl text-white"
          >
            Cookies and Similar Technologies
          </h2>
          <div ref="subText5" class="mt-3 sm:mt-4 text-left sm:text-justify">
            <p>
              This website may use cookies and similar technologies for the
              following purposes:
            </p>

            <ul class="list-disc pl-5 sm:pl-7 mt-2.5 space-y-2">
              <li>
                Essential cookies required for the website to function properly
                (for example, remembering form state or session preferences).
              </li>
              <li>
                Analytics cookies (if enabled) to collect anonymized information
                about how visitors use the site, such as page views and
                navigation paths.
              </li>
            </ul>

            <p class="mt-4">
              You can disable or delete cookies through your browser settings.
              However, disabling essential cookies may affect how certain parts
              of the website function.
            </p>
          </div>
        </section>

        <!-- Section 6 -->
        <section class="py-8 sm:py-10">
          <h2
            ref="subTitle6"
            class="font-bold text-lg sm:text-xl lg:text-2xl text-white"
          >
            Data Security
          </h2>
          <div ref="subText6" class="mt-3 sm:mt-4 text-left sm:text-justify">
            <p>
              Reasonable technical and organizational measures are used to
              protect information submitted through this website, including:
            </p>

            <ul class="list-disc pl-5 sm:pl-7 mt-2.5 space-y-2">
              <li>Secure HTTPS connections for data transmission.</li>
              <li>
                Restricted access to any stored form submissions or
                demonstration order data.
              </li>
              <li>
                No unnecessary retention of personal information beyond the
                purposes described in this policy.
              </li>
            </ul>

            <p class="mt-4">
              Please note that no method of transmission over the internet is
              completely secure, and absolute security cannot be guaranteed.
            </p>
          </div>
        </section>

        <!-- Section 7 -->
        <section class="py-8 sm:py-10">
          <h2
            ref="subTitle7"
            class="font-bold text-lg sm:text-xl lg:text-2xl text-white"
          >
            Data Retention
          </h2>
          <div ref="subText7" class="mt-3 sm:mt-4 text-left sm:text-justify">
            <p>
              Information is retained only for as long as necessary for the
              purposes described in this policy:
            </p>

            <ul class="list-disc pl-5 sm:pl-7 mt-2.5 space-y-2">
              <li>
                Contact form submissions: retained for up to 12 months after the
                inquiry is resolved, unless a longer period is required for
                demonstration or record-keeping purposes.
              </li>
              <li>
                Simulated order information: retained for the duration of the
                demonstration project or until no longer needed for showcase
                purposes.
              </li>
              <li>
                Newsletter subscriptions (if applicable): retained until you
                unsubscribe or request removal.
              </li>
            </ul>
          </div>
        </section>

        <!-- Section 8 -->
        <section class="py-8 sm:py-10">
          <h2
            ref="subTitle8"
            class="font-bold text-lg sm:text-xl lg:text-2xl text-white"
          >
            Your Privacy Rights
          </h2>
          <div ref="subText8" class="mt-3 sm:mt-4 text-left sm:text-justify">
            <p>Depending on your jurisdiction, you may have the right to:</p>

            <ul class="list-disc pl-5 sm:pl-7 mt-2.5 space-y-2">
              <li>Access the personal information we hold about you.</li>
              <li>Correct inaccurate or incomplete information.</li>
              <li>
                Request deletion of your information, subject to any legal
                retention obligations.
              </li>
              <li>
                Withdraw consent for optional communications (such as a
                newsletter) at any time.
              </li>
            </ul>
          </div>
        </section>

        <!-- Section 9 -->
        <section class="py-8 sm:py-10">
          <h2
            ref="subTitle9"
            class="font-bold text-lg sm:text-xl lg:text-2xl text-white"
          >
            Bee Farm–Specific Disclaimers
          </h2>
          <div ref="subText9" class="mt-3 sm:mt-4 text-left sm:text-justify">
            <h3 class="text-honey-light font-bold text-base sm:text-lg mt-4">
              About our products
            </h3>
            <p class="mt-2">
              Golden Comb is a demonstration project. Any honey, beeswax,
              pollen, or other bee-related products shown on this website are
              presented for illustrative purposes only. They are not intended
              for real purchase or consumption. If real products were offered,
              customers would be responsible for reviewing ingredient and
              allergen information before use.
            </p>

            <h3 class="text-honey-light font-bold text-base sm:text-lg mt-6">
              About hive visits and workshops
            </h3>
            <p class="mt-2">
              Any hive visit, apiary tour, or beekeeping workshop described on
              this website is simulated. In a real setting, visiting a bee farm
              may involve exposure to bees, natural terrain, and potential
              allergens. Visitors would be expected to follow all safety
              instructions provided by the farm and to acknowledge the inherent
              risks associated with outdoor and apiary environments.
            </p>
          </div>
        </section>

        <!-- Section 10 -->
        <section class="py-8 sm:py-10">
          <h2
            ref="subTitle10"
            class="font-bold text-lg sm:text-xl lg:text-2xl text-white"
          >
            Links to Other Websites
          </h2>
          <div ref="subText10" class="mt-3 sm:mt-4 text-left sm:text-justify">
            <p>
              This website may contain links to external platforms (for example,
              social media or portfolio pages). This Privacy Policy applies only
              to
              <strong class="text-honey-glow font-semibold">Golden Comb</strong
              >. Once you leave this website, the privacy policies of the
              destination sites apply, and we are not responsible for their
              content or data practices.
            </p>
          </div>
        </section>

        <!-- Section 11 -->
        <section class="py-8 sm:py-10">
          <h2
            ref="subTitle11"
            class="font-bold text-lg sm:text-xl lg:text-2xl text-white"
          >
            Changes to This Policy
          </h2>
          <div ref="subText11" class="mt-3 sm:mt-4 text-left sm:text-justify">
            <p>
              This Privacy Policy may be updated from time to time to reflect
              changes in the website or applicable practices. The “Last updated”
              date at the top of this page will be revised accordingly.
              Continued use of the website after an update constitutes
              acceptance of the revised policy.
            </p>
          </div>
        </section>
      </div>
    </div>
  </section>
</template>
