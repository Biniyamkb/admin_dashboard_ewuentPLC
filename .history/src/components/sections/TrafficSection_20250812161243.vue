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
      <!-- Card 1: Daily Visits -->
      <div class="bg-white p-6 rounded-lg shadow-md border border-gray-200">
        <h3 class="text-sm font-medium text-gray-500 mb-2">Daily Visits</h3>
        <div class="text-3xl font-bold text-gray-900">3,400</div>
        <p class="text-xs text-green-600">+12.5% from yesterday</p>
      </div>

      <!-- Card 2: Active Users -->
      <div class="bg-white p-6 rounded-lg shadow-md border border-gray-200">
        <h3 class="text-sm font-medium text-gray-500 mb-2">Active Users</h3>
        <div class="text-3xl font-bold text-gray-900">2,200</div>
        <p class="text-xs text-green-600">+8.2% from yesterday</p>
      </div>

      <!-- Card 3: Returning Users -->
      <div class="bg-white p-6 rounded-lg shadow-md border border-gray-200">
        <h3 class="text-sm font-medium text-gray-500 mb-2">Returning Users</h3>
        <div class="text-3xl font-bold text-gray-900">1,500</div>
        <p class="text-xs text-green-600">+15.3% from yesterday</p>
      </div>

      <!-- Card 4: Bounce Rate -->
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
      <!-- Remove ClientOnly if you are NOT using Nuxt.js -->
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
  { day: "Mon", visits: 2400, activeUsers: 1400, returning: 800 },
  { day: "Tue", visits: 2600, activeUsers: 1600, returning: 900 },
  { day: "Wed", visits: 2200, activeUsers: 1200, returning: 750 },
  { day: "Thu", visits: 3600, activeUsers: 2200, returning: 1400 },
  { day: "Fri", visits: 4000, activeUsers: 2600, returning: 1600 },
  { day: "Sat", visits: 6200, activeUsers: 3800, returning: 2400 },
  { day: "Sun", visits: 5600, activeUsers: 3400, returning: 2200 },
];

// ApexCharts Configuration for Weekly Traffic Overview Area Chart
const weeklyTrafficChartOptions = computed(() => ({
  chart: {
    type: "area",
    stacked: true,
    toolbar: { show: false },
    zoom: { enabled: false },
    animations: {
      enabled: true,
      easing: "easeinout",
      speed: 800,
      animateGradually: {
        enabled: true,
        delay: 150,
      },
      dynamicAnimation: {
        enabled: true,
        speed: 350,
      },
    },
  },
  colors: ["#8B5CF6", "#06B6D4"], // Purple for bottom layer (Returning Users), Cyan for top layer (New Users)
  dataLabels: {
    enabled: false,
  },
  stroke: {
    curve: "smooth",
    width: 0,
  },
  fill: {
    type: "solid",
    opacity: 0.8,
  },
  xaxis: {
    categories: trafficData.map((d) => d.day),
    labels: {
      style: {
        colors: "#6B7280",
      },
    },
    axisBorder: {
      show: true,
      color: "#E5E7EB",
    },
    axisTicks: {
      show: true,
      color: "#E5E7EB",
    },
  },
  yaxis: {
    labels: {
      style: {
        colors: "#6B7280",
      },
    },
    min: 0,
    max: 8000,
    tickAmount: 4,
  },
  grid: {
    show: true,
    borderColor: "#E5E7EB",
    strokeDashArray: 3,
    position: "back",
    xaxis: {
      lines: {
        show: false,
      },
    },
    yaxis: {
      lines: {
        show: true,
      },
    },
  },
  tooltip: {
    enabled: true,
    shared: true,
    intersect: false,
    theme: "light",
    style: {
      fontSize: "12px",
      fontFamily: "inherit",
      fontWeight: "normal",
    },
    // --- MODIFIED SECTION START ---
    x: {
      show: false, // Hide the default X-axis label in tooltip
    },
    y: {
      formatter: function (val: number, opts: any) {
        const dataPoint = trafficData[opts.dataPointIndex];

        const day = dataPoint.day;
        const activeUsers = dataPoint.activeUsers;
        const visits = dataPoint.visits;

        const activeUsersColor = "#06B6D4"; // Cyan/Light Blue for activeUsers
        const visitsColor = "#8B5CF6"; // Purple for visits (total visits line)

        // Construct the full tooltip content including the day
        let tooltipContent = `<b>${day}</b><br>`; // Bold the day for clarity

        if (activeUsers !== undefined) {
          tooltipContent += `<span style="color: ${activeUsersColor};">Active Users : ${activeUsers.toLocaleString()}</span><br>`;
        }
        if (visits !== undefined) {
          tooltipContent += `<span style="color: ${visitsColor};">Visits : ${visits.toLocaleString()}</span>`;
        }
        return tooltipContent;
      },
      title: {
        formatter: (seriesName) => "", // Still remove default series name title
      },
    },
    // --- MODIFIED SECTION END ---
    marker: {
      show: false,
    },
  },
  legend: {
    show: false,
  },
}));

// Series data for the Weekly Traffic Overview Chart
const weeklyTrafficSeries = computed(() => [
  {
    name: "Returning Users", // This is the bottom layer (purple)
    data: trafficData.map((d) => d.returning),
  },
  {
    name: "New Users", // This is the top layer (cyan), calculated as visits - returning
    data: trafficData.map((d) => d.visits - d.returning),
  },
]);
</script>

<style scoped>
/*
  With Tailwind CSS, this <style> block will likely remain empty
  or contain minimal custom CSS if Tailwind utilities don't cover a
  very specific design detail. The 'scoped' attribute keeps styles local.
*/
</style>
