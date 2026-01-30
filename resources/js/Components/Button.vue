<script setup lang="ts">
    withDefaults(defineProps<{
        as?: 'button' | 'a',
        href?: string,
        variant?: 'solid' | 'outline',
        size?: 'sm' | 'md' | 'lg',
    }>(), {
        as: 'button',
        variant: 'solid',
        size: 'md',
    });

    const variants = {
        solid: 'bg-sky-600 text-white hover:bg-sky-700',
        outline: 'border border-sky-600 text-sky-600 hover:bg-sky-50',
    };

    const sizes = {
        sm: 'px-3 py-1.5 text-sm',
        md: 'px-4 py-2 text-sm',
        lg: 'px-5 py-2.5 text-base',
    };
</script>

<template>
    <component
        :is="as"
        :href="href"
        :class="['inline-flex items-center rounded-lg font-semibold transition focus:outline-none focus:ring-2 focus:ring-sky-500', variants[variant], sizes[size]]"
    >
        <slot />
    </component>
</template>
