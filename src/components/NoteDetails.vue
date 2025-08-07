<script setup>
import axios from 'axios';
import { ref, watch } from 'vue';
import Notification from './Notification.vue';

const props = defineProps({
	note: Object,
});
const emit = defineEmits(['update-note']);

const showNotification = ref(false);
const editTitle = ref('');
const editDescription = ref('');

// Watch for note changes and update local state
watch(
	() => props.note,
	(note) => {
		if (note) {
			editTitle.value = note.title;
			editDescription.value = note.description;
		}
	},
	{ immediate: true }
);

function saveNote() {
	if (!props.note) return;
	axios
		.put(`http://127.0.0.1:3069/api/notes/${props.note.id}`, {
			title: editTitle.value,
			description: editDescription.value,
		})
		.then(() => {
			emit('update-note', {
				...props.note,
				title: editTitle.value,
				description: editDescription.value,
			});
			showNotification.value = true;
		})
		.catch(console.error);
	setTimeout(() => {
		showNotification.value = false;
	}, 3000);
}
</script>

<template>
	<div class="relative">
		<Notification
			:show="showNotification"
			message="Note Changed Successfully!"
			color-class="text-green-500" />
		<div
			v-if="note"
			class="p-8 bg-amber-100">
			<h2 class="text-2xl font-bold mb-4">Edit Note</h2>
			<input
				v-model="editTitle"
				class="block w-full mb-2 p-2 border-2 rounded"
				placeholder="Title" />
			<textarea
				v-model="editDescription"
				class="block w-full mb-2 p-2 border-2 rounded"
				placeholder="Description"
				rows="10"></textarea>
			<button
				class="bg-emerald-500 text-black px-4 py-2 rounded"
				@click="saveNote">
				Save
			</button>
		</div>
		<div
			v-else
			class="flex items-center justify-center h-full text-gray-400">
			Select a note to view or edit.
		</div>
	</div>
</template>
