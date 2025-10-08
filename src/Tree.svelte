<script>
  import * as d3 from "d3";
  import { onMount } from "svelte";
  import { treeData } from "./treeData.js";

  let selectedNode = null;
  let svgContainer;
  let traversalOrder = [];
  let selectedTraversal = null;

  // Traversal functions
  function preorder(node, list = []) {
    if (!node) return list;
    list.push(node);
    node.children?.forEach((child) => preorder(child, list));
    return list;
  }

  function inorder(node, list = []) {
    if (!node) return list;
    if (node.children?.[0]) inorder(node.children[0], list);
    list.push(node);
    if (node.children?.[1]) inorder(node.children[1], list);
    return list;
  }

  function postorder(node, list = []) {
    if (!node) return list;
    node.children?.forEach((child) => postorder(child, list));
    list.push(node);
    return list;
  }

  async function animateTraversal(order) {
    const nodes = d3.selectAll(".node circle");
    // reset all nodes quickly
    nodes.interrupt().transition().duration(200).attr("fill", "#93c5fd");

    for (let i = 0; i < order.length; i++) {
      await new Promise((r) => setTimeout(r, 450));
      d3.select(`#node-${order[i].data.name} circle`)
        .interrupt()
        .transition()
        .duration(300)
        .attr("fill", "#34d399")
        .attr("r", 26)
        .transition()
        .duration(200)
        .attr("r", 22);
    }

    traversalOrder = order.map((n) => n.data.name);
  }

  onMount(() => {
    // compute width from the actual container so the tree scales responsively
    const containerWidth = svgContainer?.parentElement?.clientWidth || 900;
    const width = Math.max(containerWidth, 600);
    const height = 520;

    const margin = { top: 40, right: 40, bottom: 40, left: 40 };

    const svg = d3
      .select(svgContainer)
      // keep width fluid but use a viewBox so the tree scales
      .attr("width", "100%")
      .attr("height", height)
      .attr("viewBox", `0 0 ${width} ${height}`)
      .attr("preserveAspectRatio", "xMidYMin meet")
      .classed("mx-auto block", true);

    const root = d3.hierarchy(treeData);
    const treeLayout = d3
      .tree()
      .size([
        width - margin.left - margin.right,
        height - margin.top - margin.bottom,
      ]);
    treeLayout(root);

    svg.selectAll("*").remove();

    svg
      .selectAll(".link")
      .data(root.links())
      .enter()
      .append("line")
      .attr("x1", (d) => d.source.x + margin.left)
      .attr("y1", (d) => d.source.y + margin.top)
      .attr("x2", (d) => d.target.x + margin.left)
      .attr("y2", (d) => d.target.y + margin.top)
      .attr("stroke", "#cbd5e1")
      .attr("stroke-width", 2.5)
      .attr("class", "link");

    const nodeGroup = svg
      .selectAll(".node")
      .data(root.descendants())
      .enter()
      .append("g")
      .attr("class", "node")
      .attr("id", (d) => `node-${d.data.name}`)
      .attr(
        "transform",
        (d) => `translate(${d.x + margin.left},${d.y + margin.top})`
      );

    nodeGroup
      .append("circle")
      .attr("r", 22)
      .attr("fill", "#93c5fd")
      .attr("stroke", "#1e3a8a")
      .attr("stroke-width", 2)
      .style("cursor", "pointer")
      .on("click", (event, d) => {
        selectedNode = d;
        selectedTraversal = null;
        traversalOrder = [];
      })
      .on("mouseover", function () {
        d3.select(this).transition().duration(120).attr("r", 26);
      })
      .on("mouseout", function () {
        d3.select(this).transition().duration(120).attr("r", 22);
      });

    nodeGroup
      .append("text")
      .attr("dy", 6)
      .attr("text-anchor", "middle")
      .attr("class", "font-semibold text-lg select-none pointer-events-none")
      .text((d) => d.data.name);
  });

  function runTraversal(type) {
    selectedTraversal = type;
    if (!selectedNode) return;
    let order = [];
    if (type === "Preorder") order = preorder(selectedNode);
    if (type === "Inorder") order = inorder(selectedNode);
    if (type === "Postorder") order = postorder(selectedNode);
    animateTraversal(order);
  }
</script>

<div class="w-full flex items-center gap-10 justify-center mt-8 px-4">
  <div class="card w-full max-w-4xl bg-base-100 shadow-sm border-1">
    <div class="card-body">
      <div class="flex items-center justify-between">
        <div>
          <h2 class="card-title">Tree Visualizer</h2>
          <p class="text-sm text-gray-500">
            Click a node, then pick a traversal to animate.
          </p>
        </div>

        <div class="flex items-center space-x-3">
          <div class="hidden sm:flex gap-2">
            <div class="badge badge-outline">
              Nodes: {Object.keys(treeData || {}).length}
            </div>
            {#if selectedNode}
              <div class="badge badge-primary">
                Selected: {selectedNode.data.name}
              </div>
            {/if}
            {#if selectedTraversal}
              <div class="badge badge-accent">{selectedTraversal}</div>
            {/if}
          </div>
        </div>
      </div>

      <div class="w-full border rounded-lg bg-base-200 p-3 mt-3">
        <svg bind:this={svgContainer} class="w-full h-[520px]"></svg>
      </div>

      <div class="mt-4 flex flex-col gap-7">
        <div>
          {#if selectedNode}
            <div class="btn-group" role="group" aria-label="Traversal buttons">
              <button
                class="btn btn-outline"
                on:click={() => runTraversal("Preorder")}
              >
                Preorder
              </button>
              <button
                class="btn btn-outline"
                on:click={() => runTraversal("Inorder")}
              >
                Inorder
              </button>
              <button
                class="btn btn-outline"
                on:click={() => runTraversal("Postorder")}
              >
                Postorder
              </button>
            </div>
          {:else}
            <div class="text-md text-gray-500">
              No node selected — click any node to enable traversals.
            </div>
          {/if}
        </div>

        <div class="text-md">
          {#if traversalOrder.length}
            <div class="flex items-center flex-wrap gap-2">
              <span class="font-semibold mr-2">Traversal Order:</span>
              {#each traversalOrder as name, i}
                <div class="badge badge-outline">{name}</div>
                {#if i < traversalOrder.length - 1}
                  <span class="text-gray-400 mx-1">→</span>
                {/if}
              {/each}
            </div>
          {/if}
        </div>
      </div>
    </div>
  </div>
  <div class="card w-full max-w-4xl bg-base-100 shadow-sm border-1">
    <div class="card-body">
      <div class="flex items-start justify-between gap-4">
        <div class="min-w-0">
          <div class="mt-1 space-y-4 text-md">
            <div>
              <div class="font-semibold text-lg">Tree</div>
              <div class="text-gray-600">
                A tree is a hierarchical data structure made of nodes connected
                by edges. It has a single root node, and each node may have zero
                or more children. Leaves are nodes with no children.
              </div>
              <div class="my-2 text-gray-500">
                Common uses: file systems, the DOM, expression parsing, routing,
                hierarchical menus, and data indexing (BSTs, heaps).
              </div>
            </div>

            <div class="divider pt-0"></div>

            <div class="grid grid-cols-1 gap-3">
              <div class="p-3 border rounded-lg">
                <div class="font-semibold">Preorder</div>
                <div class="text-gray-600">
                  Visit order: root → left → right. The root is processed before
                  its children.
                </div>
                <div class="mt-2">
                  <span class="font-semibold">Applications:</span>
                  <ul class="list-disc list-inside text-gray-600 mt-1">
                    <li>
                      Serialize or copy a tree (preserves root-first structure).
                    </li>
                    <li>Generate prefix notation for expression trees.</li>
                    <li>
                      Use when you need to process a parent before its children.
                    </li>
                  </ul>
                </div>
              </div>

              <div class="p-3 border rounded-lg">
                <div class="font-semibold">Inorder</div>
                <div class="text-gray-600">
                  Visit order (binary trees): left → root → right. For BSTs this
                  yields sorted order.
                </div>
                <div class="mt-2">
                  <span class="font-semibold">Applications:</span>
                  <ul class="list-disc list-inside text-gray-600 mt-1">
                    <li>
                      Retrieve items in sorted order from a Binary Search Tree.
                    </li>
                    <li>Generate infix expressions from expression trees.</li>
                    <li>
                      Useful when the relative order between subtrees matters.
                    </li>
                  </ul>
                </div>
              </div>

              <div class="p-3 border rounded-lg">
                <div class="font-semibold">Postorder</div>
                <div class="text-gray-600">
                  Visit order: left → right → root. Children are processed
                  before their parent.
                </div>
                <div class="mt-2">
                  <span class="font-semibold">Applications:</span>
                  <ul class="list-disc list-inside text-gray-600 mt-1">
                    <li>Delete or free nodes safely (bottom-up).</li>
                    <li>
                      Evaluate postfix expressions using expression trees.
                    </li>
                    <li>
                      Compute aggregate values (e.g., subtree sizes, heights)
                      that depend on children.
                    </li>
                  </ul>
                </div>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</div>
