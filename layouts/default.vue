<script setup lang="ts">
import Header from "@/components/ui/layouts/default/Header.vue";
</script>

<template>
    <div>
        <Header />
        <slot />
        <p>Footer</p>
    </div>
</template>
