<script>
    let todoItem = $state('');
    let todoList = $state([]);

    function addItem(event){
        //prevent form destroying page
        event.preventDefault();

        //add items to list
        todoList = [...todoList, {
            text: todoItem,
            done: false
        }];

        //clear item from list
        todoItem = '';

    }
    $inspect(todoList); 

    function removeItem(index){
        todoList.splice(index,1);
    }
    
</script>

<form onsubmit={addItem}>
    <input type="text" name="todo-item" id="todo-item" bind:value={todoItem}>
    <button type="submit">Add Item</button>
</form>

<div class="todo-list">
    <ul>
        {#each todoList as item, index}
            <li>
                <input type="checkbox" bind:checked={item.done}>
                <span class:done={item.done}>{item.text}</span>
                <button type="button" onclick={() => removeItem(index)}>x</button>
            </li>
        {/each}
    </ul>

</div>

<style>
    .done{
        color:gray;
        
    }
</style>
