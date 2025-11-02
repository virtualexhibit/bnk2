<template>
  <div class="timer">
    <p>⏳ You will be logged out in {{ formattedTime }}</p>
  </div>
</template>

<script>
export default {
  name: "AccountTimer",
  props: {
    duration: {
      type: Number,
      default: 300, // 5 minutes
    },
  },
  emits: ["expired"], // so parent can react when time runs out
  data() {
    return {
      timeRemaining: this.duration,
      timer: null,
    };
  },
  computed: {
    formattedTime() {
      const min = Math.floor(this.timeRemaining / 60);
      const sec = this.timeRemaining % 60;
      return `${min}:${String(sec).padStart(2, "0")}`;
    },
  },
  mounted() {
    this.startTimer();
  },
  beforeUnmount() {
    clearInterval(this.timer);
  },
  methods: {
    startTimer() {
      clearInterval(this.timer);
      this.timeRemaining = this.duration;

      this.timer = setInterval(() => {
        if (this.timeRemaining > 0) {
          this.timeRemaining--;
        } else {
          clearInterval(this.timer);
          this.$emit("expired"); // notify parent
        }
      }, 1000);
    },
    resetTimer() {
      this.startTimer();
    },
  },
};
</script>

<style scoped>
.timer {
  margin-bottom: 1rem;
  font-weight: 500;
}
</style>
