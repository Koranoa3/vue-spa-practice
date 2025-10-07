<script setup lang="ts">
import { RouterLink, RouterView } from 'vue-router'
</script>

<template>
  <header class="bg-white p-2 flex justify-between items-center border-b border-gray-300">
    <RouterLink to="../" class="p-4">戻る</RouterLink>
    <RouterLink to="/profile-edit" class="p-4">プロフィール編集</RouterLink>
      <div class="flex flex-col items-center">
        <p class="text-gray-400">RemotePhone</p>
        <h2 class="text-xl">ホーム</h2>
      </div>
    <RouterLink to="/settings" class="p-4">設定</RouterLink>
  </header>

  <main class="flex-grow p-4 bg-gray-100">
    <RouterView/>
  </main>
</template>
