<template>
  <div class="space-y-6 bg-gray-50 p-6">
    <!-- Section Header (No changes) -->
    <div>
      <h1 class="text-3xl font-bold text-gray-900">Dashboard Overview</h1>
      <p class="text-gray-500 text-lg">
        Welcome to AddisRent admin dashboard. Monitor your platform performance
        and manage operations.
      </p>
    </div>

    <!-- Key Metrics Cards Grid (No changes) -->
    <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-6">
      <!-- Card 1: Total Users -->
      <div class="bg-white p-6 rounded-lg shadow-md border border-gray-200">
        <div class="flex flex-row items-center justify-between space-y-0 pb-2">
          <h3 class="text-sm font-medium text-gray-500">Total Users</h3>
          <Users class="h-4 w-4 text-gray-500" />
        </div>
        <div class="text-3xl font-bold text-gray-900">24,580</div>
        <p class="text-xs text-gray-500">
          <span class="text-green-600">+12.5%</span> from last month
        </p>
      </div>

      <!-- Card 2: Active Listings -->
      <div class="bg-white p-6 rounded-lg shadow-md border border-gray-200">
        <div class="flex flex-row items-center justify-between space-y-0 pb-2">
          <h3 class="text-sm font-medium text-gray-500">Active Listings</h3>
          <Building class="h-4 w-4 text-gray-500" />
        </div>
        <div class="text-3xl font-bold text-gray-900">8,432</div>
        <p class="text-xs text-gray-500">
          <span class="text-green-600">+8.2%</span> from last month
        </p>
      </div>

      <!-- Card 3: Monthly Rentals -->
      <div class="bg-white p-6 rounded-lg shadow-md border border-gray-200">
        <div class="flex flex-row items-center justify-between space-y-0 pb-2">
          <h3 class="text-sm font-medium text-gray-500">Monthly Rentals</h3>
          <Home class="h-4 w-4 text-gray-500" />
        </div>
        <div class="text-3xl font-bold text-gray-900">1,247</div>
        <p class="text-xs text-gray-500">
          <span class="text-green-600">+15.3%</span> from last month
        </p>
      </div>

      <!-- Card 4: Revenue -->
      <div class="bg-white p-6 rounded-lg shadow-md border border-gray-200">
        <div class="flex flex-row items-center justify-between space-y-0 pb-2">
          <h3 class="text-sm font-medium text-gray-500">Revenue</h3>
          <DollarSign class="h-4 w-4 text-gray-500" />
        </div>
        <div class="text-3xl font-bold text-gray-900">$45,321</div>
        <p class="text-xs text-gray-500">
          <span class="text-green-600">+9.8%</span> from last month
        </p>
      </div>
    </div>

    <!-- Charts Grid -->
    <div class="grid grid-cols-1 lg:grid-cols-2 gap-6">
      <!-- User Growth Chart (No changes) -->
      <div class="bg-white p-6 rounded-lg shadow-md border border-gray-200">
        <h3 class="text-xl font-semibold text-gray-900 mb-4">
          User Growth by Type
        </h3>
        <ClientOnly>
          <VueApexCharts
            type="bar"
            height="300"
            :options="userGrowthChartOptions"
            :series="userGrowthSeries"
          ></VueApexCharts>
        </ClientOnly>
      </div>

      <!-- Daily Rentals Chart (No changes) -->
      <div class="bg-white p-6 rounded-lg shadow-md border border-gray-200">
        <h3 class="text-xl font-semibold text-gray-900 mb-4">
          Daily Rental Activity
        </h3>
        <ClientOnly>
          <VueApexCharts
            type="line"
            height="300"
            :options="dailyRentalChartOptions"
            :series="dailyRentalSeries"
          ></VueApexCharts>
        </ClientOnly>
      </div>

      <!-- Property Types Distribution Chart (No changes) -->
      <div class="bg-white p-6 rounded-lg shadow-md border border-gray-200">
        <!-- Title Font Size Adjustment -->
        <h3 class="text-lg font-semibold text-gray-900 mb-4">
          Property Types Distribution
        </h3>
        <ClientOnly>
          <VueApexCharts
            type="pie"
            height="300"
            :options="propertyTypeChartOptions"
            :series="propertyTypeSeries"
          ></VueApexCharts>
        </ClientOnly>
      </div>

      <!-- Most Popular Locations List -->
      <div class="bg-white p-6 rounded-lg shadow-md border border-gray-200">
        <h3 class="text-xl font-semibold text-gray-900 mb-4">
          Most Popular Locations
        </h3>
        <div class="space-y-4">
          <div
            v-for="item in locationData"
            :key="item.location"
            class="flex items-center justify-between"
          >
            <div class="flex items-center gap-2 text-gray-700">
              <MapPin class="h-4 w-4 text-gray-500" />
              <span>{{ item.location }}</span>
            </div>
            <div class="flex items-center gap-2">
              <div class="w-20 bg-gray-200 rounded-full h-2">
                <div
                  class="bg-black h-2 rounded-full"
                  :style="{ width: `${(item.count / 234) * 100}%` }"
                />
              </div>
              <span class="text-sm text-gray-500">{{ item.count }}</span>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
  <!-- This is the closing tag for the main wrapper div from line 2 -->
</template>

<script setup lang="ts">
import { computed } from "vue";
import VueApexCharts from "vue3-apexcharts";

// --- Icon Imports for Vue ---
import { Users, Building, Home, DollarSign, MapPin } from "lucide-vue-next";

// Data for charts and lists
const userStatsData = [
  { name: "Jan", tenants: 1200, landlords: 340, buyers: 890, sellers: 220 },
  { name: "Feb", tenants: 1400, landlords: 380, buyers: 920, sellers: 260 },
  { name: "Mar", tenants: 1600, landlords: 420, buyers: 1050, sellers: 300 },
  { name: "Apr", tenants: 1800, landlords: 450, buyers: 1180, sellers: 340 },
  { name: "May", tenants: 2100, landlords: 520, buyers: 1320, sellers: 380 },
  { name: "Jun", tenants: 2400, landlords: 580, buyers: 1450, sellers: 420 },
];

const rentalData = [
  { name: "Mon", rentals: 45 },
  { name: "Tue", rentals: 52 },
  { name: "Wed", rentals: 38 },
  { name: "Thu", rentals: 67 },
  { name: "Fri", rentals: 73 },
  { name: "Sat", rentals: 84 },
  { name: "Sun", rentals: 61 },
];

// Property type data with precise hex colors
const propertyTypeData = [
  { name: "Apartments", value: 45, color: "#8B5CF6" }, // Purple
  { name: "Houses", value: 30, color: "#06B6D4" }, // Cyan/Teal
  { name: "Commercial", value: 15, color: "#10B981" }, // Green
  { name: "Land", value: 10, color: "#F59E0B" }, // Orange
];

const locationData = [
  { location: "Bole", count: 234 },
  { location: "Kazanchis", count: 187 },
  { location: "Piassa", count: 156 },
  { location: "CMC", count: 143 },
  { location: "Gerji", count: 132 },
];

// --- ApexCharts Configurations ---

// User Growth by Type Chart Options (No changes)
const userGrowthChartOptions = computed(() => ({
  chart: {
    type: "bar",
    toolbar: { show: false },
    zoom: { enabled: false },
  },
  plotOptions: {
    bar: {
      horizontal: false,
      columnWidth: "55%",
      endingShape: "rounded",
    },
  },
  dataLabels: { enabled: false },
  stroke: { show: true, width: 2, colors: ["transparent"] },
  xaxis: {
    categories: userStatsData.map((d) => d.name),
    labels: { style: { colors: "#6B7280" } }, // text-gray-500 equivalent
    axisBorder: { show: false },
    axisTicks: { show: false },
  },
  yaxis: {
    labels: { style: { colors: "#6B7280" } }, // text-gray-500 equivalent
    min: 0,
    max: 2400,
    tickAmount: 4,
  },
  fill: { opacity: 1 },
  tooltip: {
    enabled: true,
    shared: true,
    intersect: false,
    x: {
      show: true,
      formatter: (val) => val,
    },
    y: {
      formatter: function (val: number, opts: any) {
        const seriesName = opts.w.config.series[opts.seriesIndex].name;
        const seriesColor = opts.w.config.colors[opts.seriesIndex];
        return `<span style="color: ${seriesColor};">${seriesName}: ${val.toLocaleString()}</span>`;
      },
      title: {
        formatter: (seriesName) => "",
      },
    },
    theme: "light",
    style: {
      fontSize: "12px",
      fontFamily: "inherit",
      fontWeight: "normal",
    },
    marker: {
      show: false,
    },
  },
  grid: {
    show: true,
    borderColor: "#E5E7EB", // border-gray-200 equivalent
    strokeDashArray: 3,
    position: "back",
    xaxis: { lines: { show: false } },
    yaxis: { lines: { show: true } },
  },
  legend: {
    show: false,
  },
  colors: [
    "#7c3aed", // violet-600 for Tenants
    "#10b981", // emerald-500 for Buyers
    "#06b6d4", // cyan-500 for Landlords
    "#f59e0b", // amber-500 for Sellers
  ],
}));

const userGrowthSeries = computed(() => [
  {
    name: "Tenants",
    data: userStatsData.map((d) => d.tenants),
  },
  {
    name: "Buyers",
    data: userStatsData.map((d) => d.buyers),
  },
  {
    name: "Landlords",
    data: userStatsData.map((d) => d.landlords),
  },
  {
    name: "Sellers",
    data: userStatsData.map((d) => d.sellers),
  },
]);

// Daily Rental Activity Chart Options (No changes)
const dailyRentalChartOptions = computed(() => ({
  chart: {
    type: "line",
    toolbar: { show: false },
    zoom: { enabled: false },
  },
  stroke: {
    curve: "smooth",
    width: 3,
    colors: ["#8A2BE2"], // Exact purple from your original image
  },
  markers: {
    size: 5,
    colors: ["#FFFFFF"], // Marker fill color to white (card background)
    strokeColors: ["#8A2BE2"], // Marker border color to purple
    strokeWidth: 2,
    fillOpacity: 1,
    discrete: [],
    shape: "circle",
    radius: 2,
    hover: { sizeOffset: 3 },
  },
  xaxis: {
    categories: rentalData.map((d) => d.name),
    labels: { style: { colors: "#6B7280" } }, // text-gray-500 equivalent
    axisBorder: { show: false },
    axisTicks: { show: false },
  },
  yaxis: {
    labels: { style: { colors: "#6B7280" } }, // text-gray-500 equivalent
    min: 0,
    max: 100,
    tickAmount: 4,
  },
  grid: {
    show: true,
    borderColor: "#E5E7EB", // border-gray-200 equivalent
    strokeDashArray: 3,
    position: "back",
    xaxis: { lines: { show: false } },
    yaxis: { lines: { show: true } },
  },
  tooltip: {
    y: {
      formatter: function (val: number) {
        return val.toLocaleString() + " rentals";
      },
    },
  },
}));

const dailyRentalSeries = computed(() => [
  {
    name: "Rentals",
    data: rentalData.map((d) => d.rentals),
  },
]);

// Property Types Distribution Chart Options (No changes, except for ensuring it's valid Vue)
const propertyTypeChartOptions = computed(() => ({
  chart: {
    type: "pie",
    toolbar: { show: false },
  },
  labels: propertyTypeData.map((d) => d.name),
  colors: propertyTypeData.map((d) => d.color), // Uses the specific hex colors from propertyTypeData
  legend: {
    show: false, // No separate legend needed
  },
  dataLabels: {
    enabled: true, // Labels are visible on the chart by default
    formatter: function (val: number, opts: any) {
      const name = opts.w.config.labels[opts.seriesIndex];
      return `${name}: ${val.toFixed(0)}%`; // Return plain text for ApexCharts to render
    },
    dropShadow: { enabled: false },
    style: {
      fontSize: "12px", // Smaller font size for labels
      fontFamily: "inherit",
      fontWeight: "normal",
      colors: propertyTypeData.map((d) => d.color), // Provide the colors for the labels here
    },
    connector: {
      enabled: true, // Show connector lines
      strokeWidth: 1, // Thin lines as in the image
      length: 120, // Adjust this value (e.g., 100, 150, 200) to get desired distance
    },
  },
  plotOptions: {
    pie: {
      expandOnClick: false,
    },
  },
  tooltip: {
    enabled: false, // Completely disable the tooltip on hover
  },
}));

const propertyTypeSeries = computed(() => propertyTypeData.map((d) => d.value));
</script>

<style scoped>
/* No custom CSS needed as all styling uses Tailwind classes or hex codes directly in JS */
</style>
