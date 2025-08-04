<script>
    import { page } from "$app/state";

    const pathname = $derived(page.url.pathname);

    $effect(() => console.log(pathname));
</script>

<div class="flex flex-col bg-emerald-500 w-40">
    <button class={`btn btn-ghost ${pathname == "/" ? "btn-active" : ""}`}
        >Model Papers</button
    >
    <button class={`btn btn-ghost ${pathname == "/notes" ? "btn-active" : ""}`}
        >Notes</button
    >
    <button class={`btn btn-ghost`}>Code &nearr;</button>
</div>
