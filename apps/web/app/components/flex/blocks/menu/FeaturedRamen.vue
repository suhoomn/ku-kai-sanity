<template>
  <div class="menu-featured__hero w-full">
    <div
      class="menu-featured__title-wrap w-full"
      :class="{ 'menu-featured__title-wrap--vegan': variant === 'vegan' }"
    >
      <div class="menu-featured__title-anchor">
        <p
          v-if="ramen.promoLabel"
          class="menu-featured__promo"
          :class="promoClass"
          aria-hidden="true"
        >
          {{ ramen.promoLabel }}
        </p>
        <h3
          class="menu-featured__title text-[#F3EC26]"
          :class="
            variant === 'vegan'
              ? `menu-featured__title--vegan menu-featured__title--font-${VEGAN_TITLE_FONT}`
              : 'menu-featured__title--kukai font-display'
          "
        >
          {{ ramen.title }}
        </h3>
      </div>
    </div>

    <div class="menu-featured__below-title w-full">
      <div v-if="ramen.image" class="menu-featured__photo-wrap w-full flex justify-center">
        <div class="menu-featured__photo">
          <CmPicture
            :image-object="ramen.image"
            classes="w-full h-auto object-contain"
            :lazy="true"
          />
        </div>
      </div>

      <div class="menu-featured__items flex flex-col gap-3 sm:gap-3.5 lg:gap-4 w-full">
        <div
          v-if="ingredientsText"
          class="flex items-start justify-between gap-4 md:gap-6"
        >
          <p class="menu-featured__copy flex-1 leading-snug">{{ ingredientsText }}</p>
          <span v-if="ramen.price" class="menu-featured__price shrink-0 tabular-nums text-lg sm:text-xl font-bold">
            {{ formatMenuPrice(ramen.price) }}
          </span>
        </div>

        <div v-if="ramen.addOnName" class="flex items-start justify-between gap-4 md:gap-6">
          <span class="menu-item-name text-lg sm:text-xl font-bold flex-1 leading-snug">{{ ramen.addOnName }}</span>
          <span v-if="ramen.addOnPrice" class="menu-featured__price shrink-0 tabular-nums text-lg sm:text-xl font-bold">
            {{ formatMenuPrice(ramen.addOnPrice) }}
          </span>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { computed } from 'vue';

// Font for the vegan ramen title.
// 'headline' = Montserrat thin (same as the EXTRA TOPPINGS title)
// 'yuji'     = Yuji Boku (the previous handwritten style)
// To switch back to Yuji Boku, change 'headline' to 'yuji'.
const VEGAN_TITLE_FONT = 'headline';

const props = defineProps({
  ramen: {
    type: Object,
    required: true,
  },
  variant: {
    type: String,
    required: true,
  },
});

const ingredientsText = computed(() =>
  (props.ramen.ingredients || []).filter(Boolean).join(', '),
);

const promoClass = computed(() => {
  const style = props.ramen.promoStyle === 'summer' ? 'summer' : 'plain';
  return `menu-featured__promo--${style}`;
});

function formatMenuPrice(price) {
  if (!price) {
    return '';
  }
  return String(price).replace(/\s*kr\.?\s*/gi, '');
}
</script>

<style scoped>
.menu-featured__hero,
.menu-featured__below-title,
.menu-featured__photo-wrap,
.menu-featured__photo {
  overflow: visible;
}

.menu-featured__title-wrap,
.menu-featured__title-anchor {
  overflow: visible;
}

.menu-featured__title-wrap {
  width: 100%;
}

.menu-featured__title-anchor {
  position: relative;
  display: inline-block;
  max-width: min(100%, 28rem);
}

.menu-featured__title {
  position: relative;
  z-index: 3;
  margin: 0;
  width: auto;
  text-align: left;
}

.menu-featured__promo {
  transform: translateY(calc(-100% - var(--menu-promo-gap, 0.25em)));
}


/* Overlap + spacing driven by MenuBlock CSS variables via :deep */
.menu-featured__below-title {
  margin-top: calc(-1 * var(--menu-featured-body-pull, 52px));
}

.menu-featured__photo-wrap {
  margin-top: 0;
}

.menu-featured__items {
  margin-top: 0;
}
</style>
