<script setup lang="ts">
import { computed, ref, watch } from "vue";
import EventList from "./components/EventList.vue";
import { initialEvents } from "./data/events";
import type { CampusEvent } from "./types";

// A reactive copy of the hard-coded events
const events = ref<CampusEvent[]>(initialEvents.map((e) => ({ ...e })));

const myBookings = ref<number[]>([]);
const bookingCount = computed(() => myBookings.value.length);

function onBook(id: number) {
  const event = events.value.find((event) => event.id === id);

  if (!event || event.booked >= event.capacity) {
    return;
  }

  event.booked += 1;
  myBookings.value.push(id);
}

const savedBookings = window.localStorage.getItem("myBookings");
if (savedBookings) {
  try {
    const parsed: unknown = JSON.parse(savedBookings);
    if (!Array.isArray(parsed)) {
      throw new TypeError("Saved bookings must be an array of event IDs.");
    }

    const ids: number[] = [];
    for (const value of parsed) {
      if (typeof value !== "number" || !Number.isInteger(value)) {
        throw new TypeError("Saved bookings must be an array of event IDs.");
      }
      ids.push(value);
    }

    for (const id of ids) {
      const event = events.value.find((event) => event.id === id);
      if (event && event.booked < event.capacity) {
        event.booked += 1;
        myBookings.value.push(id);
      }
    }
  } catch (error) {
    console.warn("Could not restore saved bookings:", error);
    myBookings.value = [];
  }
}

watch(
  myBookings,
  (newBookings) => {
    window.localStorage.setItem("myBookings", JSON.stringify(newBookings));
  },
  { deep: true },
);
</script>

<template>
  <main>
    <header>
      <h1>Campus Events</h1>
      <p class="mine">You have booked {{ bookingCount }} seat{{ bookingCount === 1 ? "" : "s" }}.</p>
    </header>
    <EventList :events="events" @book="onBook" />
  </main>
</template>

<style scoped>
header {
  margin-bottom: 16px;
}
.mine {
  color: #6b7280;
  margin: 0;
}
</style>
