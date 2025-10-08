<script>
  import * as d3 from "d3";
  import { onMount } from "svelte";

  export let data;
  let container;
  let svg, g;
  let traversalType = "inorder";
  let traversalOutput = [];
  const width = 800,
    height = 500;
  let root;

  const colorDefault = "#3b82f6"; // blue
  const colorVisited = "#FFA500"; // orange
  const colorHover = "#FFA500"; // red

  // Traversal methods using same root
  function preorder(node, arr = []) {
    if (!node) return arr;
    arr.push(node);
    node.children?.forEach((c) => preorder(c, arr));
    return arr;
  }

  function postorder(node, arr = []) {
    if (!node) return arr;
    node.children?.forEach((c) => postorder(c, arr));
    arr.push(node);
    return arr;
  }

  function inorder(node, arr = []) {
    if (!node) return arr;
    const c = node.children || [];
    if (c.length === 0) arr.push(node);
    else if (c.length === 1) {
      inorder(c[0], arr);
      arr.push(node);
    } else if (c.length === 2) {
      inorder(c[0], arr);
      arr.push(node);
      inorder(c[1], arr);
    } else {
      const mid = Math.floor(c.length / 2);
      for (let i = 0; i < mid; i++) inorder(c[i], arr);
      arr.push(node);
      for (let i = mid; i < c.length; i++) inorder(c[i], arr);
    }
    return arr;
  }

  function getTraversal() {
    if (traversalType === "preorder") return preorder(root);
    if (traversalType === "postorder") return postorder(root);
    return inorder(root);
  }

  async function animateTraversal() {
    traversalOutput = [];
    svg.selectAll("circle").attr("fill", colorDefault);

    const order = getTraversal();
    for (const node of order) {
      traversalOutput = [...traversalOutput, node.data.name];
      svg
        .select(`#node-${node.data.name}`)
        .transition()
        .duration(300)
        .attr("fill", colorVisited);
      await new Promise((r) => setTimeout(r, 400));
    }
  }

  function highlightAncestors(node) {
    svg.selectAll("circle").attr("stroke", "#333").attr("stroke-width", 1);
    let curr = node;
    while (curr) {
      svg
        .select(`#node-${curr.data.name}`)
        .attr("stroke", colorHover)
        .attr("stroke-width", 3);
      curr = curr.parent;
    }
  }

  onMount(() => {
    svg = d3
      .select(container)
      .append("svg")
      .attr("width", width)
      .attr("height", height)
      .attr("class", "rounded-lg bg-white shadow");

    g = svg.append("g").attr("transform", "translate(50,50)");

    const layout = d3.tree().size([width - 100, height - 100]);
    root = d3.hierarchy(data);
    layout(root);

    // Draw links
    g.selectAll(".link")
      .data(root.links())
      .enter()
      .append("line")
      .attr("x1", (d) => d.source.x)
      .attr("y1", (d) => d.source.y)
      .attr("x2", (d) => d.target.x)
      .attr("y2", (d) => d.target.y)
      .attr("stroke", "#9ca3af")
      .attr("stroke-width", 2);

    // Draw nodes
    const nodeGroup = g
      .selectAll(".node")
      .data(root.descendants())
      .enter()
      .append("g")
      .attr("transform", (d) => `translate(${d.x},${d.y})`)
      .attr("class", "cursor-pointer")
      .on("mouseenter", (e, d) => highlightAncestors(d));

    nodeGroup
      .append("circle")
      .attr("id", (d) => `node-${d.data.name}`)
      .attr("r", 20)
      .attr("fill", colorDefault)
      .attr("stroke", "#333")
      .attr("stroke-width", 1);

    nodeGroup
      .append("text")
      .attr("dy", 5)
      .attr("text-anchor", "middle")
      .attr("fill", "white")
      .attr("font-weight", "bold")
      .text((d) => d.data.name);
  });
</script>

<div class="flex gap-10 justify-center p-10 w-[100%]">
  <div class="font-semibold text-gray-700">Traversal Type:</div>
  <select bind:value={traversalType} class="select select-bordered">
    <option value="preorder">Preorder</option>
    <option value="inorder">Inorder</option>
    <option value="postorder">Postorder</option>
  </select>
  <button on:click={animateTraversal} class="btn btn-primary">Animate</button>
</div>
<div class="flex flex-row gap-10">
  <div>
    <div bind:this={container}></div>

    <div class="text-xl font-semibold text-gray-700 pt-10">
      Traversal Order:
      <span class="text-orange-300">{traversalOutput.join(" → ")}</span>
    </div>
  </div>
  <div class="h-max w-[50%] flex flex-col gap-5">
    <div class="rounded-lg bg-white shadow p-10 text-lg">
      A <span class="font-bold">Tree</span> is a non-linear hierarchical data
      structure made up of nodes, where:
      <ul class="flex gap-1 flex-col py-1 pl-4">
        <li class="list-disc">The topmost node is called the root.</li>
        <li class="list-disc">Each node can have zero or more child nodes.</li>
        <li class="list-disc">Nodes with no children are called leaf nodes.</li>
        <li class="list-disc">
          Each connection between nodes is called an edge.
        </li>
      </ul>

      Trees are widely used to represent hierarchical relationships like
      organizational charts, file systems, and XML/HTML structures.
    </div>
    <div class="rounded-lg bg-white shadow p-10 text-lg">
      <ul class="pl-4 list-disc text-gray-800 text-lg">
        <li>
          <span class="font-semibold text-blue-300">Preorder:</span> Visit
          <span class="font-medium">Root → Left → Right</span> — the root node is
          visited before its children.
        </li>
        <li>
          <span class="font-semibold text-green-300">Inorder:</span> Visit
          <span class="font-medium">Left → Root → Right</span> — the root is visited
          between its subtrees.
        </li>
        <li>
          <span class="font-semibold text-purple-300">Postorder:</span> Visit
          <span class="font-medium">Left → Right → Root</span> — the root node is
          visited after its children.
        </li>
      </ul>
    </div>
  </div>
</div>
