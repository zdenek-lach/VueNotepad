<script setup>
import axios from 'axios';
import { onMounted, ref } from 'vue';

const notes = ref([]);
const showModal = ref(false);
const showNotification = ref(false);
const newTitle = ref('');
const newDescription = ref('');

// Fetch notes from API
function fetchNotes() {
	axios
		.get('http://127.0.0.1:3069/api/notes')
		.then((response) => {
			notes.value = response.data;
		})
		.catch((error) => {
			console.error(error);
		});
}

// Add a new note via API
function addNewNote() {
	if (newTitle.value && newDescription.value) {
		axios
			.post('http://127.0.0.1:3069/api/notes', {
				title: newTitle.value,
				description: newDescription.value,
			})
			.then(() => {
				newTitle.value = '';
				newDescription.value = '';
				showModal.value = false;
				fetchNotes(); // Refresh notes after adding
				showNotification.value = true;
			})
			.catch((error) => {
				console.error(error);
			});
		setTimeout(() => {
			showNotification.value = false;
		}, 3000);
	}
}

function addNote() {
	showModal.value = true;
}
function deleteNote(id, idx) {
	axios
		.delete('http://127.0.0.1:3069/api/notes/' + id)
		.then(() => {
			notes.value.splice(idx, 1); // Remove from local list
		})
		.catch((error) => {
			console.error(error);
		});
}
function togglePin(note) {
	axios
		.patch(`http://127.0.0.1:3069/api/notes/${note.id}/pin`)
		.then(fetchNotes)
		.catch(console.error);
}

// Fetch notes on component mount
onMounted(fetchNotes);
</script>

<template>
	<div class="w-full max-w-2xl p-5 rounded-lg flex flex-col h-full">
		<button
			class="mt-4 mb-4 w-fit bg-blue-400 font-bold text-black rounded text-lg hover:bg-blue-600 cursor-pointer px-4 py-2"
			@click="addNote">
			New Note
		</button>
		<ul class="flex-1 overflow-y-auto">
			<li
				v-for="(note, idx) in [...notes].sort((a, b) =>
					a.pinned === b.pinned ? 0 : a.pinned ? -1 : 1
				)"
				:key="note.id || idx"
				class="mb-2 p-3 hover:bg-amber-200 rounded border-2 border-black cursor-pointer flex flex-col"
				@click="$emit('select', note)">
				<div class="flex items-start justify-between">
					<div class="flex-1">
						<h3 class="text-lg font-bold mb-1 break-words">
							{{ note.title }}
						</h3>
					</div>
					<div class="flex items-center space-x-2 ml-2">
						<!-- Pin icon -->
						<button
							@click.stop="togglePin(note)"
							class="p-1"
							:title="note.pinned ? 'Unpin' : 'Pin'">
							<svg
								v-if="note.pinned"
								class="text-yellow-500 size-6"
								xmlns="http://www.w3.org/2000/svg"
								fill="none"
								viewBox="0 0 24 24"
								stroke-width="2"
								stroke="currentColor">
								<path
									stroke-linecap="round"
									stroke-linejoin="round"
									d="M11.48 3.499a.562.562 0 0 1 1.04 0l2.125 5.111a.563.563 0 0 0 .475.345l5.518.442c.499.04.701.663.321.988l-4.204 3.602a.563.563 0 0 0-.182.557l1.285 5.385a.562.562 0 0 1-.84.61l-4.725-2.885a.562.562 0 0 0-.586 0L6.982 20.54a.562.562 0 0 1-.84-.61l1.285-5.386a.562.562 0 0 0-.182-.557l-4.204-3.602a.562.562 0 0 1 .321-.988l5.518-.442a.563.563 0 0 0 .475-.345L11.48 3.5Z" />
							</svg>

							<svg
								class="text-gray-500 size-6"
								v-else
								xmlns="http://www.w3.org/2000/svg"
								fill="none"
								viewBox="0 0 24 24"
								stroke-width="1.5"
								stroke="currentColor">
								<path
									stroke-linecap="round"
									stroke-linejoin="round"
									d="M11.48 3.499a.562.562 0 0 1 1.04 0l2.125 5.111a.563.563 0 0 0 .475.345l5.518.442c.499.04.701.663.321.988l-4.204 3.602a.563.563 0 0 0-.182.557l1.285 5.385a.562.562 0 0 1-.84.61l-4.725-2.885a.562.562 0 0 0-.586 0L6.982 20.54a.562.562 0 0 1-.84-.61l1.285-5.386a.562.562 0 0 0-.182-.557l-4.204-3.602a.562.562 0 0 1 .321-.988l5.518-.442a.563.563 0 0 0 .475-.345L11.48 3.5Z" />
							</svg>
						</button>
						<!-- Delete icon -->
						<button
							@click.stop="deleteNote(note.id, idx)"
							class="p-1"
							title="Delete">
							<svg
								xmlns="http://www.w3.org/2000/svg"
								fill="none"
								viewBox="0 0 24 24"
								stroke-width="1.5"
								stroke="currentColor"
								class="w-5 h-5 text-red-500">
								<path
									stroke-linecap="round"
									stroke-linejoin="round"
									d="m14.74 9-.346 9m-4.788 0L9.26 9m9.968-3.21c.342.052.682.107 1.022.166m-1.022-.165L18.16 19.673a2.25 2.25 0 0 1-2.244 2.077H8.084a2.25 2.25 0 0 1-2.244-2.077L4.772 5.79m14.456 0a48.108 48.108 0 0 0-3.478-.397m-12 .562c.34-.059.68-.114 1.022-.165m0 0a48.11 48.11 0 0 1 3.478-.397m7.5 0v-.916c0-1.18-.91-2.164-2.09-2.201a51.964 51.964 0 0 0-3.32 0c-1.18.037-2.09 1.022-2.09 2.201v.916m7.5 0a48.667 48.667 0 0 0-7.5 0" />
							</svg>
						</button>
					</div>
				</div>
				<p class="text-gray-600 text-sm break-words mt-1">
					{{ note.description }}
				</p>
			</li>
		</ul>

		<!-- Modal -->
		<div
			v-if="showModal"
			class="fixed inset-0 flex items-center justify-center bg-opacity-50 z-50 shadow-2xl">
			<div class="bg-white p-6 rounded shadow-lg w-96">
				<div class="mb-4">
					<h1 class="text-xl font-bold mb-2">Enter New Note</h1>
					<input
						type="text"
						v-model="newTitle"
						placeholder="Note Title"
						class="w-full p-2 mb-2 border-2 rounded" />
					<textarea
						v-model="newDescription"
						placeholder="Note Description"
						class="w-full p-2 mb-2 border-2 rounded"></textarea>
				</div>
				<div class="flex justify-end space-x-2">
					<button
						@click="showModal = false"
						class="bg-gray-500 text-black font-bold px-4 py-2 rounded">
						Cancel
					</button>
					<button
						@click="addNewNote"
						class="bg-blue-400 text-black font-bold px-4 py-2 rounded">
						Add Note
					</button>
				</div>
			</div>
		</div>
		<div
			v-if="showNotification"
			class="fixed inset-0 flex items-center justify-center text-3xl text-black font-bold bg-transparent z-50">
			<div class="bg-white p-6 rounded shadow-lg w-96">
				<h1 class="text-3xl font-bold mb-2 text-emerald-400">
					Note Added Successfully!
				</h1>
			</div>
		</div>
	</div>
</template>
