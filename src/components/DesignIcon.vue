<script setup>
import { asset } from "../data";
defineProps({ node: { default: "10:118" }, name: String, kind: String });
</script>
<template>
  <span class="icon" :class="kind"
    ><img :src="asset(node, name)" alt=""
  /></span>
</template>
