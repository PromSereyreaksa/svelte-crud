<script lang="ts">

    let todos = $state<string[]>([]);
    let newTodo = $state("");
    let editIndex = $state(-1);
    let editTodo = $state("");

    function addTodo() {
        if (newTodo.trim() !== "") {
            todos = [...todos, newTodo];
            newTodo = "";
        }
    }

    function deleteTodo(index: number) {
        todos = todos.filter((_, i) => i !== index);
    }

    function startEdit(index: number) {
        editIndex = index;
        editTodo = todos[index];
    }

    function saveEdit(index: number) {
        todos[index] = editTodo;
        editIndex = -1;
        editTodo = "";
    }

    function cancelEdit() {
        editIndex = -1;
        editTodo = "";
    }
</script>

<h1 class="text-2xl font-bold mb-4">Svelte test crud</h1>

<input bind:value={newTodo} placeholder="add new todo" />

<button onclick={addTodo}>add</button>

<hr class="my-4" />

{#if todos.length === 0}
    <p>no todos yet!</p>
{/if}

<ul>
    {#each todos as todo, i}
        <li class="mb-2">
            {#if editIndex === i}
                <input bind:value={editTodo} />
                <button onclick={() => saveEdit(i)}>save</button>
                <button onclick={cancelEdit}>cancel</button>
            {:else}
                {todo}
                <button onclick={() => startEdit(i)}>edit</button>
                <button onclick={() => deleteTodo(i)}>delete</button>
            {/if}
        </li>
    {/each}
</ul>

<style>
    input {
        padding: 4px 8px;
        margin-right: 4px;
    }
    button {
        margin-left: 4px;
    }
</style>
