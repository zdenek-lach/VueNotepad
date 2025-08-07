<template>
	<div
		v-if="show"
		class="fixed inset-0 flex items-center justify-center z-50"
		style="pointer-events: none">
		<div class="bg-white p-6 rounded shadow-lg w-96 text-center">
			<h1
				class="text-3xl font-bold mb-2"
				:class="colorClass">
				{{ message }}
			</h1>
		</div>
	</div>
</template>

<script setup>
const props = defineProps({
	show: Boolean,
	message: {
		type: String,
		default: 'Success!',
	},
	colorClass: {
		type: String,
		default: 'text-green-500',
	},
});
</script>
