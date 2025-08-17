<template>
  <div class="space-y-6">
    <!-- Section Header -->
    <div>
      <h1 class="text-3xl font-bold text-gray-900">Traffic Analytics</h1>
      <p class="text-gray-500 text-lg">
        Monitor website traffic and user engagement
      </p>
    </div>

    <!-- Key Metrics Cards Grid -->
    <div class="grid grid-cols-1 md:grid-cols-4 gap-4">
      <div class="bg-white p-6 rounded-lg shadow-md border border-gray-200">
        <h3 class="text-sm font-medium text-gray-500 mb-2">Daily Visits</h3>
        <div class="text-3xl font-bold text-gray-900">3,400</div>
        <p class="text-xs text-green-600">+12.5% from yesterday</p>
      </div>
      <div class="bg-white p-6 rounded-lg shadow-md border border-gray-200">
        <h3 class="text-sm font-medium text-gray-500 mb-2">Active Users</h3>
        <div class="text-3xl font-bold text-gray-900">2,200</div>
        <p class="text-xs text-green-600">+8.2% from yesterday</p>
      </div>
      <div class="bg-white p-6 rounded-lg shadow-md border border-gray-200">
        <h3 class="text-sm font-medium text-gray-500 mb-2">Returning Users</h3>
        <div class="text-3xl font-bold text-gray-900">1,500</div>
        <p class="text-xs text-green-600">+15.3% from yesterday</p>
      </div>
      <div class="bg-white p-6 rounded-lg shadow-md border border-gray-200">
        <h3 class="text-sm font-medium text-gray-500 mb-2">Bounce Rate</h3>
        <div class="text-3xl font-bold text-gray-900">24.8%</div>
        <p class="text-xs text-red-600">+2.1% from yesterday</p>
      </div>
    </div>

    <!-- Weekly Traffic Overview Chart Card -->
    <div class="bg-white p-6 rounded-lg shadow-md border border-gray-200">
      <h3 class="text-xl font-semibold text-gray-900 mb-4">
        Weekly Traffic Overview
      </h3>
      <ClientOnly>
        <VueApexCharts
          type="area"
          height="450"
          :options="weeklyTrafficChartOptions"
          :series="weeklyTrafficSeries"
        ></VueApexCharts>
      </ClientOnly>
    </div>
  </div>
</template>

<script setup lang="ts">
import { computed } from "vue";
import VueApexCharts from "vue3-apexcharts";

const trafficData = [
  { day: "Mon", visits: 3800, activeUsers: 2400 },
  { day: "Tue", visits: 4200, activeUsers: 2600 },
  { day: "Wed", visits: 3400, activeUsers: 2200 },
  { day: "Thu", visits: 4800, activeUsers: 3000 },
  { day: "Fri", visits: 5200, activeUsers: 3400 },
  { day: "Sat", visits: 6200, activeUsers: 3800 },
  { day: "Sun", visits: 5600, activeUsers: 3400 },
];

// --- ApexCharts Configuration (MODIFIED) ---
const weeklyTrafficChartOptions = computed(() => ({
  chart: {
    type: "area",
    stacked: false, // Set to false for a standard area chart look
    toolbar: { show: false },
    zoom: { enabled: false },
  },
  colors: ["#06B6D4", "#8B5CF6"], // Cyan for top (Visits), Purple for bottom (Active Users)
  dataLabels: { enabled: false },
  stroke: {
    curve: "smooth",
    width: 2, // Give the lines a slight thickness
  },
  fill: {
    type: "gradient", // Use gradient for a softer fill
    gradient: {
      opacityFrom: 0.9,
      opacityTo: 0.9,
    },
  },
  xaxis: {
    categories: trafficData.map((d) => d.day),
    labels: { style: { colors: "#6B7280" } },
    axisBorder: { show: false },
    axisTicks: { show: false },
  },
  yaxis: {
    labels: { style: { colors: "#6B7280" } },
    min: 0,
    max: 8000,
    tickAmount: 4,
  },
  grid: {
    show: true,
    borderColor: "#E5E7EB",
    strokeDashArray: 4,
    xaxis: { lines: { show: false } },
    yaxis: { lines: { show: true } },
  },
  // --- THIS IS THE CORRECTED TOOLTIP SECTION ---
  tooltip: {
    intersect: false,
    shared: true, // Keep shared true to access all data
    custom: function ({ series, seriesIndex, dataPointIndex, w }) {
      // Get the correct data point from our original trafficData array
      const dataPoint = trafficData[dataPointIndex];
      const day = dataPoint.day;
      const activeUsers = dataPoint.activeUsers.toLocaleString();
      const visits = dataPoint.visits.toLocaleString();

      // Define colors to use in the tooltip
      const activeUsersColor = "#06B6D4"; // Cyan
      const visitsColor = "#8B5CF6"; // Purple

      // Build the custom HTML for the tooltip
      return `
        <div class="apexcharts-tooltip-custom">
          <div class="apexcharts-tooltip-title">${day}</div>
          <div class="apexcharts-tooltip-series-group">
            <span class="apexcharts-tooltip-marker" style="background-color: ${activeUsersColor};"></span>
            <div class="apexcharts-tooltip-text">
              <span class="apexcharts-tooltip-y-label">activeUsers : </span>
              <span class="apexcharts-tooltip-z-label">${activeUsers}</span>
            </div>
          </div>
          <div class="apexcharts-tooltip-series-group">
            <span class="apexcharts-tooltip-marker" style="background-color: ${visitsColor};"></span>
            <div class="apexcharts-tooltip-text">
              <span class="apexcharts-tooltip-y-label">visits : </span>
              <span class="apexcharts-tooltip-z-label">${visits}</span>
            </div>
          </div>
        </div>
      `;
    },
  },
  markers: {
    size: 0, // No markers by default
    strokeWidth: 4,
    strokeColors: "#fff",
    hover: {
      size: 6, // Show a larger marker on hover
    },
  },
  legend: {
    show: false,
  },
}));

// Series data for the chart
const weeklyTrafficSeries = computed(() => [
  {
    name: "Visits", // This is the top layer (cyan)
    data: trafficData.map((d) => d.visits),
  },
  {
    name: "Active Users", // This is the bottom layer (purple)
    data: trafficData.map((d) => d.activeUsers),
  },
]);
</script>

<style>
/* Add this simple CSS to style the custom tooltip like the original */
.apexcharts-tooltip-custom {
  background: #ffffff;
  padding: 10px;
  border-radius: 5px;
  box-shadow: 0 3px 10px rgba(0, 0, 0, 0.1);
  border: 1px solid #e5e7eb;
  color: #374151;
}
.apexcharts-tooltip-title {
  font-weight: bold;
  margin-bottom: 5px;
}
.apexcharts-tooltip-series-group {
  display: flex;
  align-items: center;
  padding: 2px 0;
}
.apexcharts-tooltip-marker {
  width: 10px;
  height: 10px;
  border-radius: 50%;
  margin-right: 8px;
}
</style>
