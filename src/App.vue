<script setup>
import axios from 'axios';
import { ref } from 'vue';
import InteractiveNotesList from './components/InteractiveNotesList.vue';
import NoteDetails from './components/NoteDetails.vue';

const notes = ref([]);
const activeNote = ref(null);

function fetchNotes() {
	axios
		.get('http://127.0.0.1:3069/api/notes')
		.then((res) => (notes.value = res.data))
		.catch(console.error);
}

// Handler to update notes from child
function setNotes(newNotes) {
	notes.value = newNotes;
}

// Handler to set the active note
function setActiveNote(note) {
	activeNote.value = note;
}

// Handler to update a note in the notes array
function updateNote(updatedNote) {
	const idx = notes.value.findIndex((n) => n.id === updatedNote.id);
	if (idx !== -1) notes.value[idx] = { ...updatedNote };
	fetchNotes(); // <-- Refresh notes after update
}

// Fetch notes on mount
fetchNotes();
</script>

<template>
	<div class="min-h-screen bg-amber-100">
		<div class="flex h-[calc(100vh-4rem)]">
			<InteractiveNotesList
				class="w-1/3 h-full"
				:notes="notes"
				@update:notes="setNotes"
				@select="setActiveNote"
				:activeNote="activeNote" />
			<NoteDetails
				class="flex-1 h-full"
				:note="activeNote"
				@update-note="updateNote" />
		</div>
	</div>
</template>

<style scoped></style>
