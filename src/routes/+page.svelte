<script lang="ts">
	import { onMount } from 'svelte';

	interface Todo {
		id: number;
		text: string;
		completed: boolean;
	}

	let todos: Todo[] = [];
	let input = '';

	function saveTodos() {
		if (typeof window !== 'undefined') {
			localStorage.setItem('todos', JSON.stringify(todos));
		}
	}

	function loadTodos() {
		if (typeof window !== 'undefined') {
			const saved = localStorage.getItem('todos');
			if (saved) {
				todos = JSON.parse(saved);
			}
		}
	}

	onMount(() => {
		loadTodos();
	});

	function addTodo() {
		if (input.trim()) {
			todos = [
				...todos,
				{
					id: Date.now(),
					text: input,
					completed: false
				}
			];
			input = '';
			saveTodos();
		}
	}

	function deleteTodo(id: number) {
		todos = todos.filter((todo) => todo.id !== id);
		saveTodos();
	}

	function toggleTodo(id: number) {
		todos = todos.map((todo) => (todo.id === id ? { ...todo, completed: !todo.completed } : todo));
		saveTodos();
	}

	function handleKeypress(e: KeyboardEvent) {
		if (e.key === 'Enter') {
			addTodo();
		}
	}
</script>

<div class="min-h-screen bg-linear-to-br from-slate-900 via-purple-900 to-slate-900 px-4 py-12">
	<div class="mx-auto max-w-md">
		<div class="rounded-2xl bg-white/95 p-8 shadow-2xl backdrop-blur-sm">
			<h1
				class="mb-2 bg-linear-to-r from-purple-600 to-blue-600 bg-clip-text text-4xl font-bold text-transparent"
			>
				Tasks
			</h1>
			<p class="mb-8 text-sm text-gray-500">Stay organized and productive</p>

			<div class="mb-6 flex gap-2">
				<input
					type="text"
					bind:value={input}
					on:keypress={handleKeypress}
					placeholder="Add a new task..."
					class="flex-1 rounded-xl border border-gray-200 px-4 py-3 text-gray-800 placeholder-gray-400 transition-all focus:border-purple-500 focus:ring-2 focus:ring-purple-500/20 focus:outline-none"
				/>
				<button
					on:click={addTodo}
					class="rounded-xl bg-linear-to-r from-purple-600 to-blue-600 px-6 py-3 font-semibold text-white shadow-lg transition-all hover:scale-105 hover:shadow-xl active:scale-95"
				>
					+
				</button>
			</div>

			{#if todos.length === 0}
				<div class="py-12 text-center">
					<p class="text-gray-400">No tasks yet</p>
					<p class="mt-1 text-sm text-gray-500">Add one to get started 🚀</p>
				</div>
			{:else}
				<div class="space-y-2">
					{#each todos as todo (todo.id)}
						<li
							class="group flex items-center gap-3 rounded-xl bg-linear-to-r from-gray-50 to-gray-100 p-4 transition-all duration-200 hover:from-gray-100 hover:to-gray-200 hover:shadow-md"
						>
							<input
								type="checkbox"
								checked={todo.completed}
								on:change={() => toggleTodo(todo.id)}
								class="h-5 w-5 cursor-pointer rounded-lg border-2 border-purple-400 accent-purple-600 transition-all"
							/>
							<span
								class={`flex-1 transition-all duration-200 ${
									todo.completed ? 'text-gray-400 line-through' : 'font-medium text-gray-800'
								}`}
							>
								{todo.text}
							</span>
							<button
								on:click={() => deleteTodo(todo.id)}
								class="rounded-lg bg-red-500/10 px-3 py-1.5 text-xs font-semibold text-red-600 opacity-0 transition-all group-hover:opacity-100 hover:bg-red-500/20"
							>
								×
							</button>
						</li>
					{/each}
				</div>
				<p class="mt-6 text-center text-xs text-gray-400">
					{todos.filter((t) => !t.completed).length} of {todos.length} tasks remaining
				</p>
			{/if}
		</div>
	</div>
</div>
