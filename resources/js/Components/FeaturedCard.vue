<script setup lang="ts">
    defineProps<{
        icon: string,
        title: string,
        description: string,
    }>();
</script>

<template>
    <div class="p-6 border border-slate-200 rounded-2xl hover:shadow-lg transition">
        <img :src="icon" class="max-h-44 h-full mx-auto object-contain" />
        <h3 class="mt-4 font-semibold text-lg text-slate-900">
            {{ title }}
        </h3>
        <p class="mt-2 text-slate-600 text-sm">
            {{ description }}
        </p>
    </div>
</template>
