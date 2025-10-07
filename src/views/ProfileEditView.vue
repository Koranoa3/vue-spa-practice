<script setup lang="ts">
import ResizablePanel from '@/components/ResizablePanel.vue'
</script>

<template>
	<div class="h-full flex gap-4 items-start">

		<div class="panel flex-grow h-full">
			<h2 class="text-lg font-bold mb-4">残りの表示エリア</h2>
			<p>伸縮スペース</p>
		</div>
		<ResizablePanel :resizable="true" class="w-2/5 h-full">
			<h2 class="text-lg font-bold mb-4">Resizable Panel</h2>
			<p>内容</p>
		</ResizablePanel>
	</div>
</template>
