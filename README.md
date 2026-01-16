<script lang="ts">
  import { onMount } from "svelte";
  import * as THREE from "three";
  import { OrbitControls } from "three/examples/jsm/controls/OrbitControls.js";

  let container: HTMLDivElement;
  let tooltip: HTMLDivElement;

  // 这里修复了报错：明确定义变量
  let scene: THREE.Scene, camera: THREE.PerspectiveCamera, renderer: THREE.WebGLRenderer;
  let controls: OrbitControls;
  let animationFrameId: number;
  let raycaster = new THREE.Raycaster();
  let mouse = new THREE.Vector2();
  let pointsMesh: THREE.Points;

  let pointsData: { id: number; category: string; name: string }[] = [];

  const PALETTE = [new THREE.Color(0xf29f8e), new THREE.Color(0x8fb6d9), new THREE.Color(0xa3c989)];

  const CATEGORY_NAMES = ["Merlot / 梅洛", "Cabernet / 赤霞珠", "Chardonnay / 霞多丽"];

  function onMouseClick(event: MouseEvent) {
    if (!container) return;
    const rect = container.getBoundingClientRect();
    mouse.x = ((event.clientX - rect.left) / rect.width) * 2 - 1;
    mouse.y = -((event.clientY - rect.top) / rect.height) * 2 + 1;

    raycaster.setFromCamera(mouse, camera);
    raycaster.params.Points.threshold = 1.0;

    const intersects = raycaster.intersectObject(pointsMesh);

    if (intersects.length > 0) {
      // 修复报错：加了 ?. 和 || 0，告诉电脑如果找不到索引就用 0，防止报错
      const index = intersects[0].index || 0;
      const data = pointsData[index];

      if (data && tooltip) {
        tooltip.style.display = "block";
        tooltip.style.left = event.clientX + 10 + "px";
        tooltip.style.top = event.clientY + 10 + "px";
        tooltip.innerHTML = `
          <div style="font-weight:bold; margin-bottom:4px; color:#333;">${data.name}</div>
          <div style="font-size:12px; color:#666;">类别: ${data.category}</div>
          <div style="font-size:12px; color:#999;">ID: #${data.id}</div>
        `;
      }
    } else {
      if (tooltip) tooltip.style.display = "none";
    }
  }

  onMount(() => {
    scene = new THREE.Scene();
    scene.background = new THREE.Color(0xffffff);
    scene.fog = new THREE.FogExp2(0xffffff, 0.012);

    camera = new THREE.PerspectiveCamera(60, container.clientWidth / container.clientHeight, 0.1, 1000);
    camera.position.set(0, 40, 60);

    renderer = new THREE.WebGLRenderer({ antialias: true });
    renderer.setSize(container.clientWidth, container.clientHeight);
    container.appendChild(renderer.domElement);

    controls = new OrbitControls(camera, renderer.domElement);
    controls.enableDamping = true;
    controls.maxPolarAngle = Math.PI / 2 - 0.1;

    const gridHelper = new THREE.GridHelper(200, 50, 0xdddddd, 0xeeeeee);
    scene.add(gridHelper);

    const TOTAL_POINTS = 15000;
    const geometry = new THREE.BufferGeometry();
    const positions = [];
    const colors = [];

    const clusters = [
      { x: -25, z: -10, height: 25, spread: 12, colorIdx: 0 },
      { x: 20, z: -15, height: 30, spread: 10, colorIdx: 1 },
      { x: 5, z: 25, height: 18, spread: 15, colorIdx: 2 },
    ];

    for (let i = 0; i < TOTAL_POINTS; i++) {
      const cluster = clusters[Math.floor(Math.random() * clusters.length)];

      const u = 1 - Math.random();
      const v = Math.random();
      const radius = Math.sqrt(-2.0 * Math.log(u)) * cluster.spread;
      const angle = 2.0 * Math.PI * v;

      const x = cluster.x + radius * Math.cos(angle);
      const z = cluster.z + radius * Math.sin(angle);

      const dist = Math.sqrt((x - cluster.x) ** 2 + (z - cluster.z) ** 2);
      let y = cluster.height * Math.exp(-(dist * dist) / (2 * (cluster.spread * 0.6) ** 2));

      y += (Math.random() - 0.5) * 2;
      if (y < 0) y = 0;

      positions.push(x, y, z);

      const baseColor = PALETTE[cluster.colorIdx];
      colors.push(baseColor.r, baseColor.g, baseColor.b);

      pointsData.push({
        id: i,
        category: CATEGORY_NAMES[cluster.colorIdx],
        name: `Sample Wine ${i}`,
      });
    }

    geometry.setAttribute("position", new THREE.Float32BufferAttribute(positions, 3));
    geometry.setAttribute("color", new THREE.Float32BufferAttribute(colors, 3));

    const material = new THREE.PointsMaterial({
      size: 0.6,
      vertexColors: true,
      transparent: true,
      opacity: 0.7,
      sizeAttenuation: true,
    });

    pointsMesh = new THREE.Points(geometry, material);
    scene.add(pointsMesh);

    window.addEventListener("click", onMouseClick);

    const animate = () => {
      animationFrameId = requestAnimationFrame(animate);
      controls.update();
      renderer.render(scene, camera);
    };
    animate();

    const handleResize = () => {
      if (!container) return;
      camera.aspect = container.clientWidth / container.clientHeight;
      camera.updateProjectionMatrix();
      renderer.setSize(container.clientWidth, container.clientHeight);
    };
    window.addEventListener("resize", handleResize);

    return () => {
      window.removeEventListener("resize", handleResize);
      window.removeEventListener("click", onMouseClick);
      cancelAnimationFrame(animationFrameId);
      if (renderer && renderer.domElement) {
        container.removeChild(renderer.domElement);
      }
      geometry.dispose();
      material.dispose();
    };
  });
</script>

<div bind:this={container} style="width: 100%; height: 100vh; cursor: crosshair;" />

<div
  bind:this={tooltip}
  style="
  display: none;
  position: fixed;
  background: rgba(255, 255, 255, 0.95);
  border: 1px solid #ddd;
  padding: 10px 15px;
  border-radius: 8px;
  box-shadow: 0 4px 12px rgba(0,0,0,0.15);
  pointer-events: none;
  font-family: sans-serif;
  z-index: 1000;
  min-width: 150px;
"
></div>
