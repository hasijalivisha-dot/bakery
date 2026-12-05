# bakery
import { createFileRoute, Link } from "@tanstack/react-router";
import { ArrowDown, ArrowRight, ShieldCheck } from "lucide-react";
import { useState } from "react";

import heroBakeryAsset from "@/assets/bakery-cover-ink.webp.asset.json";
import cakesAsset from "@/assets/bakery-cakes-ink.webp.asset.json";
import pastriesAsset from "@/assets/bakery-pastries-ink.webp.asset.json";
import savoryAsset from "@/assets/bakery-savory-ink.webp.asset.json";
import { BranchOrderPanel } from "@/components/branch-order-panel";
import { MenuExplorer } from "@/components/menu-explorer";
import { Button } from "@/components/ui/button";
import { AVERAGE_COST_FOR_TWO, MARQUEE_ITEMS, SAFETY_MEASURES } from "@/data/cute-bites";

export const Route = createFileRoute("/")({
  head: () => ({
    meta: [
      { title: "Cute Bites Faridabad — Fresh Cakes, Pastries & Café" },
      {
        name: "description",
        content:
          "Cute Bites in NIT 1, NIT 5, and Sector 10 Faridabad. Fruit, chocolate, red velvet & mousse cakes, pastries, donuts, pizza, Chinese, pasta, patties & burgers. Avg. ₹400 for two.",
      },
      { property: "og:title", content: "Cute Bites Faridabad — Fresh Cakes, Pastries & Café" },
      {
        property: "og:description",
        content:
          "Spotless hygiene, rider hand-wash safety, and irresistible cakes & café snacks across Faridabad. Order on Zomato, Swiggy, or visit in-store.",
      },
      { property: "og:type", content: "website" },
      { name: "twitter:card", content: "summary_large_image" },
    ],
  }),
  component: HomePage,
});

const GALLERY_TRIO = [
  {
    title: "Celebration Cakes",
    caption: "Fruit cake, chocolate, red velvet & silky mousse.",
    image: cakesAsset.url,
  },
  {
    title: "Pastries & Donuts",
    caption: "Freshly glazed rings and layered cream slices.",
    image: pastriesAsset.url,
  },
  {
    title: "Hot Café Savories",
    caption: "Pizza, Chinese, pasta, flaky patties & burgers.",
    image: savoryAsset.url,
  },
];

function HomePage() {
  const [activeSafetyId, setActiveSafetyId] = useState(SAFETY_MEASURES[0]?.id ?? "rider-hand-wash");

  return (
    <div>
      <section
        aria-label="Cover page"
        className="relative flex min-h-[calc(100svh-4rem)] flex-col justify-between overflow-hidden"
      >
        <img
          src={heroBakeryAsset.url}
          alt="Hand-drawn floral botanical sketch of Cute Bites red velvet, chocolate, and fruit cakes"
          className="hero-kenburns absolute inset-0 h-full w-full object-cover object-right"
        />
        <div className="absolute inset-0 bg-gradient-to-r from-background/95 via-background/75 to-background/5" />
        <div className="absolute inset-0 bg-gradient-to-b from-background/90 via-background/85 to-background/65 md:hidden" />

        <svg
          aria-hidden="true"
          viewBox="0 0 200 200"
          fill="none"
          className="floral-sway-c absolute top-[14%] right-[12%] h-40 w-40 text-primary/25"
        >
          <path
            d="M18 182C52 148 84 108 106 46M62 130C50 118 48 100 58 86M62 130C76 128 88 116 92 102M92 84C86 66 92 48 108 40"
            stroke="currentColor"
            strokeWidth="1.6"
            strokeLinecap="round"
            strokeLinejoin="round"
          />
          <circle cx="108" cy="36" r="6" stroke="currentColor" strokeWidth="1.4" />
        </svg>
        <svg
          aria-hidden="true"
          viewBox="0 0 200 200"
          fill="none"
          className="floral-sway-d absolute bottom-[16%] left-[46%] h-36 w-36 text-hygiene/25"
        >
          <path
            d="M182 18C150 56 116 96 92 158M138 72C152 84 154 102 144 116M138 72C124 74 112 86 108 100"
            stroke="currentColor"
            strokeWidth="1.6"
            strokeLinecap="round"
            strokeLinejoin="round"
          />
          <circle cx="90" cy="164" r="6.5" stroke="currentColor" strokeWidth="1.4" />
        </svg>
        <svg aria-hidden="true" viewBox="0 0 40 40" className="sparkle-2 absolute top-[26%] right-[28%] h-5 w-5 text-champagne">
          <path d="M20 2C22 12 28 18 38 20C28 22 22 28 20 38C18 28 12 22 2 20C12 18 18 12 20 2Z" fill="currentColor" />
        </svg>
        <svg aria-hidden="true" viewBox="0 0 40 40" className="sparkle-4 absolute bottom-[28%] right-[8%] h-6 w-6 text-primary/50">
          <path d="M20 2C22 12 28 18 38 20C28 22 22 28 20 38C18 28 12 22 2 20C12 18 18 12 20 2Z" fill="currentColor" />
        </svg>

        <div className="relative mx-auto flex w-full max-w-6xl flex-1 items-center px-4 py-16 sm:px-6 sm:py-24">
          <div className="max-w-2xl">
            <p className="text-xs font-semibold tracking-[0.22em] text-primary uppercase">
              Faridabad · NIT 1 · NIT 5 · Sector 10
            </p>
            <h1 className="mt-4 font-display text-6xl leading-[1.02] font-semibold tracking-tight text-foreground sm:text-7xl lg:text-8xl">
              Cute Bites
            </h1>
            <p className="mt-3 font-display text-2xl font-medium text-primary sm:text-3xl">
              Every Bite Sweet. Every Kitchen Spotless.
            </p>
            <svg
              aria-hidden="true"
              viewBox="0 0 220 22"
              fill="none"
              className="mt-5 h-5 w-44 text-primary/70"
            >
              <path
                d="M2 11H84M136 11H218M96 11C103 4 117 4 124 11C117 18 103 18 96 11Z"
                stroke="currentColor"
                strokeWidth="1.4"
                strokeLinecap="round"
              />
              <circle cx="110" cy="11" r="2.5" fill="currentColor" />
            </svg>
            <p className="mt-5 max-w-xl text-lg leading-relaxed text-foreground/85">
              From velvet cakes and glazed donuts to hot pizzas, Chinese, pasta, patties, and
              burgers — crafted fresh across Faridabad at an average of ₹{AVERAGE_COST_FOR_TWO} for
              two.
            </p>
            <div className="mt-9 flex flex-wrap gap-3">
              <Button asChild size="lg" variant="hero">
                <Link to="/menu">
                  Explore the Menu
                  <ArrowRight className="h-4 w-4" />
                </Link>
              </Button>
              <Button asChild size="lg" variant="outline">
                <a href="#locations">Order or Visit Us</a>
              </Button>
            </div>
          </div>
        </div>

        <div className="relative flex justify-center pb-6">
          <a
            href="#story"
            className="inline-flex items-center gap-2 rounded-full border border-border/80 bg-background/80 px-4 py-2 text-xs font-medium tracking-widest text-foreground/80 uppercase backdrop-blur-sm transition-colors hover:border-primary/40 hover:text-primary"
          >
            <span>Scroll to enter</span>
            <ArrowDown className="scroll-cue-bounce h-3.5 w-3.5" />
          </a>
        </div>
      </section>

      <section id="story" aria-label="Featured flavours" className="scroll-mt-20 overflow-hidden border-y border-border bg-surface-warm/70 py-4 backdrop-blur-xs">
        <div className="marquee-track flex items-center gap-8">
          {[...MARQUEE_ITEMS, ...MARQUEE_ITEMS].map((label, index) => (
            <span
              key={`${label}-${index}`}
              className="flex items-center gap-8 font-display text-lg font-medium whitespace-nowrap text-foreground/85"
            >
              <span>{label}</span>
              <span aria-hidden="true" className="h-1.5 w-1.5 rounded-full bg-primary/60" />
            </span>
          ))}
        </div>
      </section>

      <section className="mx-auto max-w-6xl px-4 py-20 sm:px-6">
        <div className="max-w-2xl">
          <h2 className="font-display text-4xl font-semibold tracking-tight text-foreground sm:text-5xl">
            Baked for celebrations, tossed for cravings
          </h2>
          <p className="mt-3 text-base leading-relaxed text-muted-foreground">
            Whether you are picking up a midnight cake or stopping by for an evening snack date,
            everything is prepared fresh to order.
          </p>
        </div>

        <div className="mt-10 grid gap-6 md:grid-cols-3">
          {GALLERY_TRIO.map((card) => (
            <div
              key={card.title}
              className="card-elevate overflow-hidden rounded-3xl border border-border/80 bg-card"
            >
              <div className="aspect-[4/3] overflow-hidden bg-muted">
                <img
                  src={card.image}
                  alt={card.title}
                  loading="lazy"
                  className="h-full w-full object-cover transition-transform duration-700 hover:scale-105"
                />
              </div>
              <div className="p-6">
                <h3 className="font-display text-2xl font-semibold text-foreground">{card.title}</h3>
                <p className="mt-2 text-sm leading-relaxed text-muted-foreground">{card.caption}</p>
              </div>
            </div>
          ))}
        </div>
      </section>

      <section id="menu" className="scroll-mt-20 border-y border-border/70 bg-surface-warm/55 py-20">
        <div className="mx-auto max-w-6xl px-4 sm:px-6">
          <div className="flex flex-col justify-between gap-4 sm:flex-row sm:items-end">
            <div>
              <h2 className="font-display text-4xl font-semibold tracking-tight text-foreground sm:text-5xl">
                Explore the Cute Bites Menu
              </h2>
              <p className="mt-2 text-base text-muted-foreground">
                Filter by craving and tap any item to read our tasting note or order immediately.
              </p>
            </div>
            <Button asChild variant="outline">
              <Link to="/menu">Full Menu Page</Link>
            </Button>
          </div>
          <div className="mt-8">
            <MenuExplorer />
          </div>
        </div>
      </section>

      <section id="hygiene" className="mx-auto max-w-6xl scroll-mt-20 px-4 py-20 sm:px-6">
        <div className="grid gap-10 lg:grid-cols-12 lg:items-center">
          <div className="lg:col-span-5">
            <h2 className="font-display text-4xl font-semibold tracking-tight text-foreground sm:text-5xl">
              Cleanliness is our first ingredient
            </h2>
            <p className="mt-4 text-base leading-relaxed text-muted-foreground">
              Great taste only counts when it feels safe. Every Cute Bites kitchen follows strict
              hygiene checks — including mandatory rider hand-wash before every dispatch.
            </p>
          </div>

          <div className="flex flex-col gap-3 lg:col-span-7">
            {SAFETY_MEASURES.map((measure) => {
              const expanded = measure.id === activeSafetyId;
              return (
                <button
                  key={measure.id}
                  type="button"
                  aria-expanded={expanded}
                  onClick={() => setActiveSafetyId(measure.id)}
                  className={
                    expanded
                      ? "cursor-pointer rounded-2xl border-2 border-hygiene bg-card p-6 text-left shadow-sm transition-all"
                      : "cursor-pointer rounded-2xl border border-border bg-card/70 p-6 text-left transition-colors hover:bg-card"
                  }
                >
                  <div className="flex items-center justify-between gap-4">
                    <span className="font-display text-xl font-semibold text-foreground">
                      {measure.title}
                    </span>
                    <ShieldCheck className="h-5 w-5 shrink-0 text-hygiene" />
                  </div>
                  {expanded && (
                    <p className="mt-3 text-sm leading-relaxed text-muted-foreground">
                      {measure.detail}
                    </p>
                  )}
                </button>
              );
            })}
          </div>
        </div>
      </section>

      <section id="locations" className="scroll-mt-20 border-t border-border/70 bg-surface-warm/65 py-20">
        <div className="mx-auto max-w-6xl px-4 sm:px-6">
          <div className="max-w-2xl">
            <h2 className="font-display text-4xl font-semibold tracking-tight text-foreground sm:text-5xl">
              Three Faridabad spots, three ways to enjoy
            </h2>
            <p className="mt-3 text-base text-muted-foreground">
              Choose your nearest branch in NIT 1, NIT 5, or Sector 10 to order on Zomato, order on
              Swiggy, or drop by our physical store.
            </p>
          </div>
          <div className="mt-10">
            <BranchOrderPanel />
          </div>
        </div>
      </section>
    </div>
  );
}
