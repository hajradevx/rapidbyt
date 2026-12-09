<script setup lang="ts">
definePageMeta({ layout: "default" });
useSeoMeta({
  title: "About RapidByt — Web Performance & SEO Agency",
  description:
    "RapidByt is a web performance and SEO agency helping businesses build faster, higher-ranking, and more profitable websites.",
  ogTitle: "About RapidByt — Web Performance & SEO Agency",
  ogDescription:
    "We diagnose digital bottlenecks and engineer solutions that make your business faster, smarter, and more profitable.",
  ogImage: "https://rapidbyt.com/og-image.png",
  ogImageAlt: "About RapidByt — Web Performance & SEO Agency",
  twitterCard: "summary_large_image",
  twitterTitle: "About RapidByt — Web Performance & SEO Agency",
  twitterDescription:
    "We diagnose digital bottlenecks and engineer solutions that make your business faster, smarter, and more profitable.",
  twitterImage: "https://rapidbyt.com/og-image.png",
  keywords:
    "about RapidByt, web performance agency, SEO agency Pakistan, website optimization company",
});
useHead({
  link: [{ rel: "canonical", href: "https://rapidbyt.com/about" }],
  script: [
    {
      type: "application/ld+json",
      innerHTML: JSON.stringify({
        "@context": "https://schema.org",
        "@type": "AboutPage",
        name: "About RapidByt",
        url: "https://rapidbyt.com/about",
        description:
          "RapidByt is a web performance and SEO agency helping businesses build faster, higher-ranking, and more profitable websites.",
        mainEntity: {
          "@type": "Organization",
          name: "RapidByt",
          url: "https://rapidbyt.com",
          logo: "https://rapidbyt.com/img/logo.png",
          description: "Web performance optimization, SEO, and software development agency.",
          contactPoint: {
            "@type": "ContactPoint",
            telephone: "+92-316-863-6339",
            contactType: "customer service",
            availableLanguage: ["English", "Urdu"],
          },
          sameAs: [
            "https://twitter.com/rapidbyt",
            "https://linkedin.com/company/rapidbyt",
            "https://github.com/rapidbyt",
          ],
          member: [
            {
              "@type": "Person",
              name: "Ahmad Raza",
              jobTitle: "Web Performance Engineer",
              worksFor: { "@type": "Organization", name: "RapidByt" },
              url: "https://rapidbyt.com/about#ahmad-raza",
              knowsAbout: ["Core Web Vitals", "Cloudflare Workers", "Nuxt", "Website Performance"],
            },
            {
              "@type": "Person",
              name: "Sara Malik",
              jobTitle: "SEO & Growth Specialist",
              worksFor: { "@type": "Organization", name: "RapidByt" },
              url: "https://rapidbyt.com/about#sara-malik",
              knowsAbout: ["Technical SEO", "Schema Markup", "Google Ads", "Content Strategy"],
            },
          ],
        },
      }),
    },
  ],
});
</script>

<template>
  <UPage>
    <div class="absolute inset-0 -z-10 pointer-events-none overflow-hidden">
      <div
        class="absolute top-0 right-1/3 w-96 h-96 bg-sky-400/10 dark:bg-sky-500/8 rounded-full blur-3xl"
      />
    </div>

    <UContainer class="py-20 max-w-4xl">
      <!-- Hero -->
      <div class="text-center mb-16">
        <div
          class="inline-flex items-center gap-2 px-4 py-1.5 rounded-full bg-sky-50 dark:bg-sky-900/30 border border-sky-200 dark:border-sky-800 text-sky-700 dark:text-sky-400 text-sm font-medium mb-6"
        >
          <UIcon name="i-lucide-users" class="w-4 h-4" />
          Who We Are
        </div>
        <h1
          class="text-4xl sm:text-5xl font-black tracking-tight text-zinc-900 dark:text-white mb-6"
        >
          We make websites
          <span class="gradient-text">fast, visible, and profitable</span>
        </h1>
        <p class="text-zinc-500 dark:text-zinc-400 text-lg max-w-2xl mx-auto leading-relaxed">
          RapidByt is a web performance and SEO agency. We help businesses diagnose exactly what's
          slowing them down online — and fix it with precision.
        </p>
      </div>

      <!-- Mission -->
      <div class="grid sm:grid-cols-3 gap-6 mb-16">
        <div
          class="rounded-2xl border border-zinc-200 dark:border-zinc-800 bg-white dark:bg-zinc-900 p-6"
        >
          <div
            class="w-10 h-10 rounded-xl bg-sky-100 dark:bg-sky-900/40 flex items-center justify-center mb-4"
          >
            <UIcon name="i-lucide-zap" class="w-5 h-5 text-sky-600 dark:text-sky-400" />
          </div>
          <h3 class="font-black text-zinc-900 dark:text-white mb-2">Performance First</h3>
          <p class="text-sm text-zinc-500 dark:text-zinc-400 leading-relaxed">
            Every millisecond matters. We obsess over Core Web Vitals, LCP, CLS, and INP to give
            your users a fast, smooth experience.
          </p>
        </div>
        <div
          class="rounded-2xl border border-zinc-200 dark:border-zinc-800 bg-white dark:bg-zinc-900 p-6"
        >
          <div
            class="w-10 h-10 rounded-xl bg-emerald-100 dark:bg-emerald-900/40 flex items-center justify-center mb-4"
          >
            <UIcon name="i-lucide-search" class="w-5 h-5 text-emerald-600 dark:text-emerald-400" />
          </div>
          <h3 class="font-black text-zinc-900 dark:text-white mb-2">SEO That Ranks</h3>
          <p class="text-sm text-zinc-500 dark:text-zinc-400 leading-relaxed">
            Technical SEO done right — structured data, crawlability, page speed signals — so Google
            finds and ranks your content.
          </p>
        </div>
        <div
          class="rounded-2xl border border-zinc-200 dark:border-zinc-800 bg-white dark:bg-zinc-900 p-6"
        >
          <div
            class="w-10 h-10 rounded-xl bg-indigo-100 dark:bg-indigo-900/40 flex items-center justify-center mb-4"
          >
            <UIcon
              name="i-lucide-bar-chart-2"
              class="w-5 h-5 text-indigo-600 dark:text-indigo-400"
            />
          </div>
          <h3 class="font-black text-zinc-900 dark:text-white mb-2">Revenue Focused</h3>
          <p class="text-sm text-zinc-500 dark:text-zinc-400 leading-relaxed">
            Faster sites convert better. We tie every optimization to business outcomes — more
            leads, more sales, lower bounce rates.
          </p>
        </div>
      </div>

      <!-- Story -->
      <div
        class="rounded-2xl border border-zinc-200 dark:border-zinc-800 bg-white dark:bg-zinc-900 p-8 sm:p-10 mb-10"
      >
        <h2 class="text-2xl font-black text-zinc-900 dark:text-white mb-4">Our Story</h2>
        <div class="prose prose-zinc dark:prose-invert max-w-none">
          <p>
            RapidByt was founded with a simple observation: most businesses know their website is
            slow, but don't know exactly what to fix or where to start. Generic advice doesn't cut
            it — every site has different bottlenecks.
          </p>
          <p>
            We built a free diagnosis tool and a team of specialists who translate PageSpeed scores
            into actionable fixes. Whether it's a WordPress site loading in 8 seconds or a React app
            with a broken INP score, we've seen it and fixed it.
          </p>
          <p>
            Today we work with businesses across e-commerce, SaaS, and professional services —
            helping them turn slow, invisible websites into their best-performing sales channel.
          </p>
        </div>
      </div>

      <!-- Expertise -->
      <div class="mb-10">
        <h2 class="text-2xl font-black text-zinc-900 dark:text-white mb-6 text-center">
          What We're Known For
        </h2>
        <div class="grid sm:grid-cols-2 gap-4">
          <div
            class="rounded-2xl border border-zinc-200 dark:border-zinc-800 bg-white dark:bg-zinc-900 p-6 flex gap-4"
          >
            <div
              class="w-10 h-10 rounded-xl bg-sky-100 dark:bg-sky-900/40 flex items-center justify-center shrink-0"
            >
              <UIcon name="i-lucide-gauge" class="w-5 h-5 text-sky-600 dark:text-sky-400" />
            </div>
            <div>
              <h3 class="font-black text-zinc-900 dark:text-white mb-1">Core Web Vitals Fixes</h3>
              <p class="text-sm text-zinc-500 dark:text-zinc-400">
                Average improvement of 58 points on PageSpeed Insights. We diagnose LCP, CLS, and
                INP and fix the root causes — not symptoms.
              </p>
            </div>
          </div>
          <div
            class="rounded-2xl border border-zinc-200 dark:border-zinc-800 bg-white dark:bg-zinc-900 p-6 flex gap-4"
          >
            <div
              class="w-10 h-10 rounded-xl bg-emerald-100 dark:bg-emerald-900/40 flex items-center justify-center shrink-0"
            >
              <UIcon
                name="i-lucide-trending-up"
                class="w-5 h-5 text-emerald-600 dark:text-emerald-400"
              />
            </div>
            <div>
              <h3 class="font-black text-zinc-900 dark:text-white mb-1">Technical SEO Audits</h3>
              <p class="text-sm text-zinc-500 dark:text-zinc-400">
                Structured data, crawlability, canonical issues, schema markup — the technical
                foundation that determines whether your content ranks.
              </p>
            </div>
          </div>
          <div
            class="rounded-2xl border border-zinc-200 dark:border-zinc-800 bg-white dark:bg-zinc-900 p-6 flex gap-4"
          >
            <div
              class="w-10 h-10 rounded-xl bg-indigo-100 dark:bg-indigo-900/40 flex items-center justify-center shrink-0"
            >
              <UIcon name="i-lucide-cloud" class="w-5 h-5 text-indigo-600 dark:text-indigo-400" />
            </div>
            <div>
              <h3 class="font-black text-zinc-900 dark:text-white mb-1">
                Edge-Native Architecture
              </h3>
              <p class="text-sm text-zinc-500 dark:text-zinc-400">
                Cloudflare Workers, D1, and R2 deployments that eliminate cold starts and bring your
                site 20–50ms from every visitor on earth.
              </p>
            </div>
          </div>
          <div
            class="rounded-2xl border border-zinc-200 dark:border-zinc-800 bg-white dark:bg-zinc-900 p-6 flex gap-4"
          >
            <div
              class="w-10 h-10 rounded-xl bg-rose-100 dark:bg-rose-900/40 flex items-center justify-center shrink-0"
            >
              <UIcon
                name="i-lucide-shield-check"
                class="w-5 h-5 text-rose-600 dark:text-rose-400"
              />
            </div>
            <div>
              <h3 class="font-black text-zinc-900 dark:text-white mb-1">Security & Uptime</h3>
              <p class="text-sm text-zinc-500 dark:text-zinc-400">
                24/7 monitoring, SSL management, WAF configuration, and vulnerability scanning —
                99.98% average managed uptime.
              </p>
            </div>
          </div>
        </div>
      </div>

      <!-- Team -->
      <div
        class="rounded-2xl border border-zinc-200 dark:border-zinc-800 bg-white dark:bg-zinc-900 p-8 sm:p-10 mb-10"
      >
        <h2 class="text-2xl font-black text-zinc-900 dark:text-white mb-2">The RapidByt Team</h2>
        <p class="text-sm text-zinc-500 dark:text-zinc-400 mb-8">
          Every article on this blog is written by a named team member with direct, hands-on
          experience — not generic advice.
        </p>

        <!-- Ahmad Raza -->
        <div
          class="flex flex-col sm:flex-row gap-5 p-6 rounded-2xl border border-zinc-100 dark:border-zinc-800 bg-zinc-50 dark:bg-zinc-900/60 mb-4"
          id="ahmad-raza"
        >
          <div class="shrink-0">
            <div
              class="w-16 h-16 rounded-full bg-sky-100 dark:bg-sky-900/50 flex items-center justify-center text-sky-700 dark:text-sky-300 font-black text-xl select-none"
            >
              AR
            </div>
          </div>
          <div class="flex-1 min-w-0">
            <div class="flex flex-wrap items-center gap-2 mb-1">
              <h3 class="font-black text-zinc-900 dark:text-white">Ahmad Raza</h3>
              <span
                class="text-xs font-semibold px-2 py-0.5 rounded-full bg-sky-100 dark:bg-sky-900/40 text-sky-700 dark:text-sky-400"
                >Web Performance Engineer</span
              >
            </div>
            <p class="text-xs text-zinc-400 mb-2">Lahore, Pakistan · 7 years experience</p>
            <p class="text-sm text-zinc-500 dark:text-zinc-400 leading-relaxed">
              Specialises in Core Web Vitals remediation, Cloudflare edge architecture, and
              full-stack web development with Nuxt and Next.js. Has diagnosed and fixed performance
              issues on 200+ WordPress, WooCommerce, and headless sites. Writes the technical
              performance, development, and security content on this blog.
            </p>
            <div class="flex flex-wrap gap-2 mt-3">
              <span
                class="text-xs px-2 py-0.5 rounded-full bg-zinc-100 dark:bg-zinc-800 text-zinc-500"
                >Core Web Vitals</span
              >
              <span
                class="text-xs px-2 py-0.5 rounded-full bg-zinc-100 dark:bg-zinc-800 text-zinc-500"
                >Cloudflare Workers</span
              >
              <span
                class="text-xs px-2 py-0.5 rounded-full bg-zinc-100 dark:bg-zinc-800 text-zinc-500"
                >Nuxt / Vue</span
              >
              <span
                class="text-xs px-2 py-0.5 rounded-full bg-zinc-100 dark:bg-zinc-800 text-zinc-500"
                >WordPress Optimisation</span
              >
            </div>
          </div>
        </div>

        <!-- Sara Malik -->
        <div
          class="flex flex-col sm:flex-row gap-5 p-6 rounded-2xl border border-zinc-100 dark:border-zinc-800 bg-zinc-50 dark:bg-zinc-900/60"
          id="sara-malik"
        >
          <div class="shrink-0">
            <div
              class="w-16 h-16 rounded-full bg-emerald-100 dark:bg-emerald-900/50 flex items-center justify-center text-emerald-700 dark:text-emerald-300 font-black text-xl select-none"
            >
              SM
            </div>
          </div>
          <div class="flex-1 min-w-0">
            <div class="flex flex-wrap items-center gap-2 mb-1">
              <h3 class="font-black text-zinc-900 dark:text-white">Sara Malik</h3>
              <span
                class="text-xs font-semibold px-2 py-0.5 rounded-full bg-emerald-100 dark:bg-emerald-900/40 text-emerald-700 dark:text-emerald-400"
                >SEO & Growth Specialist</span
              >
            </div>
            <p class="text-xs text-zinc-400 mb-2">Karachi, Pakistan · 6 years experience</p>
            <p class="text-sm text-zinc-500 dark:text-zinc-400 leading-relaxed">
              Technical SEO strategist focused on Pakistani and international markets. Specialises
              in structured data, schema markup, crawlability audits, and content strategy for
              organic growth. Has grown organic traffic for 50+ businesses across e-commerce,
              professional services, and SaaS. Writes the SEO, analytics, and business growth
              content on this blog.
            </p>
            <div class="flex flex-wrap gap-2 mt-3">
              <span
                class="text-xs px-2 py-0.5 rounded-full bg-zinc-100 dark:bg-zinc-800 text-zinc-500"
                >Technical SEO</span
              >
              <span
                class="text-xs px-2 py-0.5 rounded-full bg-zinc-100 dark:bg-zinc-800 text-zinc-500"
                >Schema Markup</span
              >
              <span
                class="text-xs px-2 py-0.5 rounded-full bg-zinc-100 dark:bg-zinc-800 text-zinc-500"
                >Google Ads</span
              >
              <span
                class="text-xs px-2 py-0.5 rounded-full bg-zinc-100 dark:bg-zinc-800 text-zinc-500"
                >Content Strategy</span
              >
            </div>
          </div>
        </div>

        <div class="mt-6 pt-6 border-t border-zinc-100 dark:border-zinc-800">
          <p class="text-sm text-zinc-500 dark:text-zinc-400 text-center leading-relaxed">
            All content is based on real client work, real audits, and measurable outcomes — not
            recycled advice. Every claim comes from something we've actually built or fixed.
          </p>
        </div>
      </div>

      <!-- Contact CTA -->
      <div class="text-center">
        <p class="text-zinc-500 dark:text-zinc-400 mb-4">Want to work with us or just say hello?</p>
        <div class="flex items-center justify-center gap-3 flex-wrap">
          <UButton
            label="Get Free Audit"
            to="/contact"
            size="lg"
            color="primary"
            trailing-icon="i-lucide-arrow-right"
          />
          <UButton
            label="Free Diagnosis"
            to="/diagnose"
            size="lg"
            variant="outline"
            color="primary"
            leading-icon="i-lucide-scan-search"
          />
        </div>
        <p class="text-sm text-zinc-400 mt-4">
          <UIcon name="i-lucide-mail" class="w-3.5 h-3.5 inline mr-1" />
          <a href="mailto:info.rapidbyt@gmail.com" class="hover:text-sky-500 transition-colors"
            >info.rapidbyt@gmail.com</a
          >
        </p>
      </div>
    </UContainer>
  </UPage>
</template>
