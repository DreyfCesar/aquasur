<script setup lang="ts">
    import { Link } from '@inertiajs/vue3';
    import { computed } from 'vue';

    const props = defineProps<{
        href: string,
    }>();

    const anchor = computed(() => props.href.startsWith('#'));
</script>

<template>
    <div class="text-blue-600 hover:text-blue-900">
        <a v-if="anchor" :href>
            <slot />
        </a>
        <Link v-else :href>
            <slot />
        </Link>
    </div>
</template>
