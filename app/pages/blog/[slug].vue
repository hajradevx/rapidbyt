<script setup lang="ts">
import type { ContentNavigationItem } from "@nuxt/content";

const route = useRoute();
const slug = route.params.slug as string;

// ── Current post ─────────────────────────────────────────
const { data: post } = await useAsyncData(`blog-${slug}`, () =>
  queryCollection("blog").where("path", "=", `/blog/${slug}`).first(),
);

if (!post.value) {
  throw createError({ statusCode: 404, statusMessage: "Post not found" });
}

// ── Related posts in same category (for left sidebar) ────
const { data: relatedPosts } = await useAsyncData(`blog-related-${slug}`, () =>
  queryCollection("blog").where("category", "=", post.value!.category).order("date", "DESC").all(),
);

// Transform blog posts into ContentNavigationItem[] for UContentNavigation
const categoryNavigation = computed<ContentNavigationItem[]>(() => {
  if (!relatedPosts.value) return [];
  return relatedPosts.value.map((p) => ({
    title: p.title,
    path: p.path,
    active: p.path === `/blog/${slug}`,
  }));
});

// ── SEO ──────────────────────────────────────────────────
const canonicalUrl = `https://rapidbyt.com/blog/${slug}`;

// SVG images are not supported by social platforms (Facebook, Twitter/X, LinkedIn, WhatsApp).
// Fall back to the generic og-image.png when the post image is an SVG.
const postImage = post.value.image;
const isSvg = postImage?.toLowerCase().endsWith(".svg");
const ogImage =
  postImage && !isSvg ? `https://rapidbyt.com${postImage}` : "https://rapidbyt.com/og-image.png";

useSeoMeta({
  title: `${post.value.title} | RapidByt`,
  description: post.value.description,
  ogTitle: post.value.title,
  ogDescription: post.value.description,
  ogType: "article",
  ogImage,
  ogImageAlt: post.value.title,
  twitterCard: "summary_large_image",
  twitterTitle: post.value.title,
  twitterDescription: post.value.description,
  twitterImage: ogImage,
  articlePublishedTime: post.value.date,
  articleAuthor: post.value.authorUrl ?? "https://rapidbyt.com/about",
  articleTag: post.value.tags?.join(", "),
  articleSection: post.value.category,
});

useHead({
  link: [{ rel: "canonical", href: canonicalUrl }],
  script: [
    {
      type: "application/ld+json",
      innerHTML: JSON.stringify({
        "@context": "https://schema.org",
        "@type": "BlogPosting",
        headline: post.value.title,
        description: post.value.description,
        image: ogImage,
        datePublished: post.value.date,
        dateModified: post.value.updatedAt ?? post.value.date,
        author: {
          "@type": "Person",
          name: post.value.author ?? "RapidByt Team",
          url: post.value.authorUrl ?? "https://rapidbyt.com/about",
          jobTitle: post.value.authorRole,
          worksFor: {
            "@type": "Organization",
            name: "RapidByt",
            url: "https://rapidbyt.com",
          },
        },
        publisher: {
          "@type": "Organization",
          name: "RapidByt",
          logo: {
            "@type": "ImageObject",
            url: "https://rapidbyt.com/img/logo.png",
          },
        },
        mainEntityOfPage: {
          "@type": "WebPage",
          "@id": canonicalUrl,
        },
        url: canonicalUrl,
        keywords: post.value.tags?.join(", "),
        articleSection: post.value.category,
        inLanguage: "en",
        wordCount: post.value.body?.children
          ? JSON.stringify(post.value.body).split(/\s+/).length
          : undefined,
      }),
    },
    {
      // BreadcrumbList: Home > Blog > Article — improves SERP appearance
      type: "application/ld+json",
      innerHTML: JSON.stringify({
        "@context": "https://schema.org",
        "@type": "BreadcrumbList",
        itemListElement: [
          {
            "@type": "ListItem",
            position: 1,
            name: "Home",
            item: "https://rapidbyt.com",
          },
          {
            "@type": "ListItem",
            position: 2,
            name: "Blog",
            item: "https://rapidbyt.com/blog",
          },
          {
            "@type": "ListItem",
            position: 3,
            name: post.value.title,
            item: canonicalUrl,
          },
        ],
      }),
    },
  ],
});

function formatDate(d: string) {
  return new Date(d).toLocaleDateString("en-US", {
    year: "numeric",
    month: "long",
    day: "numeric",
  });
}
</script>

<template>
  <UPage v-if="post">
    <!-- ── LEFT: same-category article navigation ─────────── -->
    <template #left>
      <UPageAside class="pl-4 pr-3 lg:pl-6">
        <div class="py-6">
          <!-- Category header -->
          <div
            class="flex items-center gap-3 p-3 mb-4 rounded-xl border border-zinc-200 dark:border-zinc-800 bg-zinc-50 dark:bg-zinc-900/60"
          >
            <div
              class="size-9 shrink-0 rounded-lg bg-primary/10 text-primary flex items-center justify-center"
            >
              <UIcon name="i-lucide-layers" class="size-4.5" />
            </div>

            <div class="min-w-0 flex-1">
              <p class="text-xs text-zinc-400 dark:text-zinc-500">Category</p>
              <p class="text-sm font-black text-zinc-900 dark:text-white truncate">
                {{ post.category }}
              </p>
            </div>

            <UBadge
              :label="String(relatedPosts?.length ?? 0)"
              variant="soft"
              color="primary"
              size="sm"
            />
          </div>

          <!-- Navigation list -->
          <UContentNavigation
            :navigation="categoryNavigation"
            highlight
            color="primary"
            :collapsible="false"
            :ui="{
              link: 'items-start py-2',
              linkTitle: 'whitespace-normal line-clamp-2 leading-snug',
            }"
          />

          <USeparator class="my-5" />

          <UButton
            to="/blog"
            variant="soft"
            color="neutral"
            size="sm"
            block
            leading-icon="i-lucide-layout-grid"
            label="All articles"
          />
        </div>
      </UPageAside>
    </template>

    <!-- ── CENTER: article content ────────────────────────── -->
    <UContainer class="py-12 max-w-none">
      <!-- Back -->
      <NuxtLink
        to="/blog"
        class="inline-flex items-center gap-1.5 text-sm text-zinc-500 dark:text-zinc-400 hover:text-sky-600 dark:hover:text-sky-400 transition-colors mb-8"
      >
        <UIcon name="i-lucide-arrow-left" class="w-4 h-4" />
        Back to Blog
      </NuxtLink>

      <!-- Meta header -->
      <div class="mb-10">
        <div class="flex flex-wrap items-center gap-3 mb-4 text-xs text-zinc-400">
          <span
            class="px-2.5 py-1 rounded-full bg-sky-100 dark:bg-sky-900/40 text-sky-700 dark:text-sky-400 font-semibold"
          >
            {{ post.category }}
          </span>
          <span class="flex items-center gap-1.5">
            <UIcon name="i-lucide-calendar" class="w-3.5 h-3.5" />
            {{ formatDate(post.date) }}
          </span>
          <span class="flex items-center gap-1.5">
            <UIcon name="i-lucide-clock" class="w-3.5 h-3.5" />
            {{ post.readTime }} min read
          </span>
          <span class="flex items-center gap-1.5">
            <UIcon name="i-lucide-user" class="w-3.5 h-3.5" />
            {{ post.author ?? "RapidByt Team" }}
            <span v-if="post.authorRole" class="text-zinc-300 dark:text-zinc-600">·</span>
            <span v-if="post.authorRole" class="text-zinc-400">{{ post.authorRole }}</span>
          </span>
        </div>

        <h1
          class="text-3xl sm:text-4xl font-black tracking-tight text-zinc-900 dark:text-white leading-tight mb-4"
        >
          {{ post.title }}
        </h1>

        <p class="text-zinc-500 dark:text-zinc-400 text-lg leading-relaxed">
          {{ post.description }}
        </p>

        <!-- Tags + Share -->
        <div class="flex flex-wrap items-center justify-between gap-3 mt-5">
          <div v-if="post.tags?.length" class="flex flex-wrap gap-1.5">
            <span
              v-for="tag in post.tags"
              :key="tag"
              class="text-xs font-medium px-2.5 py-1 rounded-full bg-zinc-100 dark:bg-zinc-800 text-zinc-500 dark:text-zinc-400"
            >
              #{{ tag }}
            </span>
          </div>
          <BlogShareButton
            :url="canonicalUrl"
            :title="post.title"
            :description="post.description"
          />
        </div>
      </div>

      <!-- Hero cover image -->
      <div
        v-if="post.image"
        class="w-full rounded-2xl overflow-hidden mb-10 border border-zinc-200 dark:border-zinc-800 aspect-[800/420]"
      >
        <NuxtImg
          :src="post.image"
          :alt="post.title"
          width="800"
          height="420"
          class="w-full h-full object-cover"
          priority
        />
      </div>

      <!-- Article body -->
      <div
        class="prose prose-zinc dark:prose-invert max-w-none prose-headings:font-black prose-a:text-sky-600 dark:prose-a:text-sky-400 prose-a:no-underline hover:prose-a:underline prose-code:text-sky-600 dark:prose-code:text-sky-400"
      >
        <ContentRenderer :value="post" />
      </div>

      <!-- Bottom share + DiagnoseWidget -->
      <div class="mt-16">
        <div
          class="flex flex-col sm:flex-row items-start sm:items-center justify-between gap-4 p-5 rounded-2xl border border-zinc-200 dark:border-zinc-800 bg-zinc-50 dark:bg-zinc-900 mb-8"
        >
          <div>
            <p class="font-black text-zinc-900 dark:text-white text-sm">Found this helpful?</p>
            <p class="text-xs text-zinc-500 dark:text-zinc-400 mt-0.5">
              Share it with someone who needs it.
            </p>
          </div>
          <BlogShareButton
            :url="canonicalUrl"
            :title="post.title"
            :description="post.description"
          />
        </div>

        <!-- Author bio — EEAT signal for Google -->
        <div
          class="flex items-start gap-4 p-5 rounded-2xl border border-zinc-200 dark:border-zinc-800 bg-white dark:bg-zinc-900 mb-8"
        >
          <div
            class="w-12 h-12 rounded-full flex items-center justify-center shrink-0 font-black text-base select-none"
            :class="
              post.author === 'Sara Malik'
                ? 'bg-emerald-100 dark:bg-emerald-900/50 text-emerald-700 dark:text-emerald-300'
                : 'bg-sky-100 dark:bg-sky-900/50 text-sky-700 dark:text-sky-300'
            "
          >
            {{
              (post.author ?? "RapidByt Team")
                .split(" ")
                .map((n: string) => n[0])
                .join("")
                .slice(0, 2)
            }}
          </div>
          <div>
            <p class="font-black text-zinc-900 dark:text-white text-sm mb-0.5">
              {{ post.author ?? "RapidByt Team" }}
            </p>
            <p class="text-xs text-zinc-400 mb-1.5">
              {{ post.authorRole ?? "RapidByt Team" }}
            </p>
            <p class="text-xs text-zinc-500 dark:text-zinc-400 leading-relaxed">
              <template v-if="post.author === 'Ahmad Raza'">
                Web performance engineer specialising in Core Web Vitals, Cloudflare edge
                architecture, and full-stack development. Has diagnosed performance issues on 200+
                sites. All technical content is based on direct client work and real audits.
              </template>
              <template v-else-if="post.author === 'Sara Malik'">
                SEO and growth specialist focused on Pakistani and international markets. Has grown
                organic traffic for 50+ businesses across e-commerce, SaaS, and professional
                services. All SEO content is based on real campaigns and measurable outcomes.
              </template>
              <template v-else>
                Web performance engineers, technical SEO specialists, and full-stack developers.
                Content is written from direct client work and real audits.
              </template>
            </p>
            <NuxtLink
              :to="post.authorUrl ?? '/about'"
              class="inline-flex items-center gap-1 text-xs text-sky-600 dark:text-sky-400 hover:underline mt-1.5"
            >
              About {{ post.author ?? "the team" }}
              <UIcon name="i-lucide-arrow-right" class="w-3 h-3" />
            </NuxtLink>
          </div>
        </div>

        <BlogDiagnoseWidget />
      </div>
    </UContainer>

    <!-- ── RIGHT: table of contents ──────────────────────── -->
    <template #right>
      <UPageAside class="pl-3 pr-4 lg:pr-6">
        <div class="py-6">
          <UContentToc
            :links="post.body?.toc?.links"
            highlight
            color="primary"
            title="On this page"
          />
        </div>
      </UPageAside>
    </template>
  </UPage>
</template>
