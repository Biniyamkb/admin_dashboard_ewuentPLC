<template>
  <div class="space-y-6 bg-gray-50 p-6">
    <!-- Section Header -->
    <div>
      <h1 class="text-3xl font-bold text-gray-900">Dashboard Overview</h1>
      <p class="text-gray-500 text-lg">
        Welcome to AddisRent admin dashboard. Monitor your platform performance
        and manage operations.
      </p>
    </div>

    <!-- Key Metrics Cards Grid -->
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
      <!-- Other cards remain the same -->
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
      <!-- User Growth Chart -->
      <div class="bg-white p-6 rounded-lg shadow-md border border-gray-200">
        <h3 class="text-xl font-semibold text-gray-900 mb-4">
          User Growth by Type
        </h3>
        <ClientOnly
          ><VueApexCharts
            type="bar"
            height="300"
            :options="userGrowthChartOptions"
            :series="userGrowthSeries"
          ></VueApexCharts
        ></ClientOnly>
      </div>
      <!-- Daily Rentals Chart -->
      <div class="bg-white p-6 rounded-lg shadow-md border border-gray-200">
        <h3 class="text-xl font-semibold text-gray-900 mb-4">
          Daily Rental Activity
        </h3>
        <ClientOnly
          ><VueApexCharts
            type="line"
            height="300"
            :options="dailyRentalChartOptions"
            :series="dailyRentalSeries"
          ></VueApexCharts
        ></ClientOnly>
      </div>
      <!-- Property Types Distribution Chart -->
      <div class="bg-white p-6 rounded-lg shadow-md border border-gray-200">
        <h3 class="text-lg font-semibold text-gray-900 mb-4">
          Property Types Distribution
        </h3>
        <ClientOnly
          ><VueApexCharts
            type="pie"
            height="300"
            :options="propertyTypeChartOptions"
            :series="propertyTypeSeries"
          ></VueApexCharts
        ></ClientOnly>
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
              <MapPin class="h-4 w-4 text-gray-500" /><span>{{
                item.location
              }}</span>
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
</template>

<script setup lang="ts">
import { computed } from "vue";
import VueApexCharts from "vue3-apexcharts";
import { Users, Building, Home, DollarSign, MapPin } from "lucide-vue-next";

// Data for charts and lists
const propertyTypeData = [
  { name: "Apartments", value: 45, color: "#8B5CF6" },
  { name: "Houses", value: 30, color: "#06B6D4" },
  { name: "Commercial", value: 15, color: "#10B981" },
  { name: "Land", value: 10, color: "#F59E0B" },
];
const locationData = [
  { location: "Bole", count: 234 },
  { location: "Kazanchis", count: 187 },
  { location: "Piassa", count: 156 },
  { location: "CMC", count: 143 },
  { location: "Gerji", count: 132 },
];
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

// --- ApexCharts Configurations ---

// User Growth Chart Options (Unchanged)
const userGrowthChartOptions = computed(() => ({
  /* ... original options ... */
}));
const userGrowthSeries = computed(() => [
  { name: "Tenants", data: userStatsData.map((d) => d.tenants) },
  { name: "Buyers", data: userStatsData.map((d) => d.buyers) },
  { name: "Landlords", data: userStatsData.map((d) => d.landlords) },
  { name: "Sellers", data: userStatsData.map((d) => d.sellers) },
]);
// Daily Rental Chart Options (Unchanged)
const dailyRentalChartOptions = computed(() => ({
  /* ... original options ... */
}));
const dailyRentalSeries = computed(() => [
  { name: "Rentals", data: rentalData.map((d) => d.rentals) },
]);

// --- Property Types Distribution Chart (MODIFIED) ---
const propertyTypeChartOptions = computed(() => ({
  chart: {
    type: "pie",
    toolbar: { show: false },
  },
  // These labels are used by the formatter
  labels: propertyTypeData.map((d) => d.name),
  // These colors are applied to the slices
  colors: propertyTypeData.map((d) => d.color),
  // Add a white stroke between slices for better separation
  stroke: {
    colors: ["#fff"],
    width: 2,
  },
  // No separate legend box is needed
  legend: {
    show: false,
  },
  // MODIFIED: dataLabels now focuses only on text style and format
  dataLabels: {
    enabled: true,
    formatter: function (val: number, opts: any) {
      const name = opts.w.config.labels[opts.seriesIndex];
      return `${name}: ${val.toFixed(0)}%`;
    },
    style: {
      fontSize: "14px",
      fontFamily: "inherit",
      fontWeight: "500",
      // Set a single dark color for all labels to ensure they are visible
      colors: ["#4A5568"],
    },
    dropShadow: {
      enabled: false,
    },
  },
  // MODIFIED: Added plotOptions to control label position
  plotOptions: {
    pie: {
      expandOnClick: false,
      dataLabels: {
        // This is the key property that pushes the labels outside the pie chart
        offset: 45,
      },
    },
  },
  // The tooltip is not needed as the labels are always visible
  tooltip: {
    enabled: false,
  },
}));

const propertyTypeSeries = computed(() => propertyTypeData.map((d) => d.value));
</script>

<style scoped>
/* No changes needed */
</style>
