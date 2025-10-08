<script>
  import Tree from "./Tree.svelte";

  const data = {
    name: "1",
    children: [
      {
        name: "2",
        children: [
          { name: "4" },
          {
            name: "5",
            children: [{ name: "6" }, { name: "7" }, { name: "8" }],
          },
        ],
      },
      { name: "3" },
    ],
  };
</script>

<main
  class="min-h-screen bg-gray-100 flex flex-col items-center justify-center p-8"
>
  <h1 class="text-3xl font-bold mb-6 text-gray-800">
    Tree Traversal Visualizer
  </h1>
  <Tree {data} />
</main>
