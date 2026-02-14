<script>
  import { onMount } from "svelte";
  import ChemicalStructure from "./ChemicalStructure.svelte";

  export let points = [];
  export let xField = "x";
  export let yField = "y";
  export let labelField = "label";
  export let smilesField = "smiles";
  export let width = 520;
  export let height = 360;
  export let pointRadius = 6;
  export let backgroundColor = "#fff";
  export let pointColor = "#1e88e5";
  export let title = "";
  export let xLabel = "X";
  export let yLabel = "Y";

  const padding = { top: 20, right: 24, bottom: 48, left: 56 };

  let selectedPoint = null;

  const sanitizeNumber = (value) => {
    const n = Number(value);
    return Number.isFinite(n) ? n : null;
  };

  const getExtent = (values) => {
    if (!values.length) {
      return [0, 1];
    }

    const min = Math.min(...values);
    const max = Math.max(...values);

    if (min === max) {
      const delta = Math.abs(min) || 1;
      return [min - delta, max + delta];
    }

    return [min, max];
  };

  const scaleValue = (value, domainMin, domainMax, rangeMin, rangeMax) => {
    if (domainMax === domainMin) return (rangeMin + rangeMax) / 2;
    const ratio = (value - domainMin) / (domainMax - domainMin);
    return rangeMin + ratio * (rangeMax - rangeMin);
  };

  $: validPoints = (points ?? [])
    .map((point) => ({
      raw: point,
      x: sanitizeNumber(point?.[xField]),
      y: sanitizeNumber(point?.[yField]),
      label: point?.[labelField] ?? "",
      smiles: point?.[smilesField] ?? ""
    }))
    .filter((point) => point.x !== null && point.y !== null && point.smiles);

  $: xValues = validPoints.map((point) => point.x);
  $: yValues = validPoints.map((point) => point.y);

  $: [xMin, xMax] = getExtent(xValues);
  $: [yMin, yMax] = getExtent(yValues);

  const tickCount = 5;

  const buildTicks = (min, max) => {
    if (min === max) {
      return [min];
    }

    const ticks = [];
    const step = (max - min) / (tickCount - 1);

    for (let i = 0; i < tickCount; i++) {
      ticks.push(min + step * i);
    }

    return ticks;
  };

  $: xTicks = buildTicks(xMin, xMax);
  $: yTicks = buildTicks(yMin, yMax);

  const formatTick = (value) => {
    if (Math.abs(value) >= 1000 || Math.abs(value) < 0.01) {
      return value.toExponential(1);
    }
    return Number.parseFloat(value.toFixed(2));
  };

  const handleSelect = (point) => {
    selectedPoint = point;
  };

  const closeOverlay = () => {
    selectedPoint = null;
  };

  const handleKeydown = (event, point) => {
    if (event.key === "Enter" || event.key === " ") {
      event.preventDefault();
      handleSelect(point);
    }
  };

  onMount(() => {
    const onEscape = (event) => {
      if (event.key === "Escape" && selectedPoint) {
        closeOverlay();
      }
    };

    window.addEventListener("keydown", onEscape);
    return () => window.removeEventListener("keydown", onEscape);
  });
</script>

<div class="scatter-structure">
  {#if title}
    <h3>{title}</h3>
  {/if}

  {#if !validPoints.length}
    <div class="empty">表示可能なデータポイントがありません。</div>
  {:else}
    <div class="plot-wrapper" style={`width:${width}px;`}>
      <svg
        class="plot"
        width={width}
        height={height}
        role="img"
        style={`background-color:${backgroundColor};`}
        aria-label={`${title || "scatterplot"}。ポイントをクリックすると構造がオーバーレイ表示されます。`}
      >
        <g transform={`translate(${padding.left},${padding.top})`}>
          <line
            class="axis"
            x1={0}
            y1={height - padding.top - padding.bottom}
            x2={width - padding.left - padding.right}
            y2={height - padding.top - padding.bottom}
          />
          <line class="axis" x1={0} y1={0} x2={0} y2={height - padding.top - padding.bottom} />

          {#each xTicks as tick}
            {#if Number.isFinite(tick)}
              <g
                transform={`translate(${scaleValue(
                  tick,
                  xMin,
                  xMax,
                  0,
                  width - padding.left - padding.right
                )},${height - padding.top - padding.bottom})`}
              >
                <line class="tick" y2="6" />
                <text class="tick-label x" y="20">{formatTick(tick)}</text>
              </g>
            {/if}
          {/each}

          {#each yTicks as tick}
            {#if Number.isFinite(tick)}
              <g
                transform={`translate(0,${scaleValue(
                  tick,
                  yMax,
                  yMin,
                  0,
                  height - padding.top - padding.bottom
                )})`}
              >
                <line class="tick" x2="-6" />
                <text class="tick-label y" x="-10" dy="0.32em">{formatTick(tick)}</text>
              </g>
            {/if}
          {/each}

          {#each validPoints as point}
            <circle
              class:active={selectedPoint === point}
              cx={scaleValue(point.x, xMin, xMax, 0, width - padding.left - padding.right)}
              cy={scaleValue(point.y, yMax, yMin, 0, height - padding.top - padding.bottom)}
              r={pointRadius}
              tabindex="0"
              aria-label={`${point.label || "ポイント"} (${xLabel}: ${point.x}, ${yLabel}: ${point.y})。クリックで構造を表示。`}
              style={`--point-color:${pointColor};`}
              on:click={() => handleSelect(point)}
              on:keydown={(event) => handleKeydown(event, point)}
            />
          {/each}
        </g>

        <text
          class="axis-label"
          x={padding.left + (width - padding.left - padding.right) / 2}
          y={height - 10}
        >
          {xLabel}
        </text>
        <text
          class="axis-label"
          transform={`translate(16,${padding.top + (height - padding.top - padding.bottom) / 2}) rotate(-90)`}
        >
          {yLabel}
        </text>
      </svg>
    </div>
  {/if}
</div>

{#if selectedPoint}
  <div class="overlay-backdrop" role="presentation" on:click={closeOverlay}>
    <div
      class="overlay-card"
      role="dialog"
      aria-modal="true"
      aria-label={selectedPoint.label || "化学構造オーバーレイ"}
      on:click|stopPropagation
    >
      <button class="close-button" type="button" on:click={closeOverlay} aria-label="閉じる">
        ×
      </button>
      <div class="structure-meta">
        <h4>{selectedPoint.label || "選択中のポイント"}</h4>
        <p>{xLabel}: {selectedPoint.x}</p>
        <p>{yLabel}: {selectedPoint.y}</p>
      </div>
      <ChemicalStructure smiles={selectedPoint.smiles} width={280} height={220} title="" />
    </div>
  </div>
{/if}

<style>
  .scatter-structure {
    display: flex;
    flex-direction: column;
    gap: 1rem;
  }

  h3 {
    margin: 0;
  }

  .plot-wrapper {
    display: inline-flex;
  }

  svg {
    border: 1px solid #e0e0e0;
    border-radius: 8px;
  }

  .axis {
    stroke: #444;
    stroke-width: 1;
  }

  .tick {
    stroke: #666;
  }

  .tick-label {
    font-size: 0.75rem;
    fill: #444;
  }

  .tick-label.x {
    text-anchor: middle;
  }

  .tick-label.y {
    text-anchor: end;
  }

  circle {
    fill: var(--point-color, #1e88e5);
    opacity: 0.8;
    cursor: pointer;
    transform-box: fill-box;
    transform-origin: center;
    transition: transform 0.15s ease, opacity 0.15s ease;
  }

  circle.active,
  circle:focus,
  circle:hover {
    opacity: 1;
    transform: scale(1.2);
    outline: none;
  }

  .axis-label {
    fill: #333;
    font-weight: 600;
    text-anchor: middle;
  }

  .overlay-backdrop {
    position: fixed;
    inset: 0;
    background: rgba(17, 24, 39, 0.55);
    display: flex;
    align-items: center;
    justify-content: center;
    z-index: 1000;
    padding: 1rem;
  }

  .overlay-card {
    position: relative;
    width: min(92vw, 420px);
    background: #fff;
    border-radius: 12px;
    border: 1px solid #e5e7eb;
    padding: 1rem 1rem 0.75rem;
    box-shadow: 0 12px 30px rgba(17, 24, 39, 0.25);
  }

  .close-button {
    position: absolute;
    top: 0.5rem;
    right: 0.5rem;
    border: none;
    border-radius: 999px;
    width: 2rem;
    height: 2rem;
    font-size: 1.25rem;
    line-height: 1;
    cursor: pointer;
    color: #111827;
    background: #f3f4f6;
  }

  .close-button:hover {
    background: #e5e7eb;
  }

  .structure-meta {
    text-align: center;
    margin-bottom: 0.5rem;
  }

  .structure-meta h4 {
    margin: 0 0 0.25rem;
  }

  .structure-meta p {
    margin: 0;
    color: #4b5563;
  }

  .empty {
    padding: 1rem;
    border: 1px dashed #ccc;
    border-radius: 8px;
    text-align: center;
    color: #666;
  }

  @media (max-width: 700px) {
    svg {
      width: 100%;
      height: auto;
    }

    .overlay-card {
      width: min(94vw, 360px);
    }
  }
</style>
