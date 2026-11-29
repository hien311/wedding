<script setup lang="ts">
const { wedding } = useAppConfig()
</script>

<template>
  <section id="event" class="section event">
    <div class="container">
      <div class="intro reveal">
        <p class="section-label">Lịch trình</p>
        <h2 class="section-title">Hai ngày quan trọng</h2>
      </div>

      <div class="events reveal">
        <article
          v-for="item in wedding.events"
          :key="item.title"
          class="event-card"
          :class="{ featured: item.featured }"
        >
          <div class="meta">
            <div class="calendar" aria-hidden="true">
              <span class="month">Thg {{ item.month }}</span>
              <strong class="day">{{ item.day }}</strong>
            </div>
            <div class="when">
              <p class="when-main">
                <span class="time">{{ item.time }}</span>
                <span class="sep">·</span>
                <span class="date">{{ item.date }}</span>
              </p>
              <p v-if="item.lunar" class="lunar">{{ item.lunar }}</p>
            </div>
          </div>
          <div class="body">
            <p class="badge">{{ item.title }}</p>
            <p class="note">{{ item.note }}</p>
          </div>
        </article>
      </div>

      <div class="venue-block reveal">
        <div class="venue">
          <span>Địa điểm</span>
          <strong>{{ wedding.venue }}</strong>
          <p>{{ wedding.address }}</p>
        </div>

        <div class="map-wrap">
          <iframe
            class="map"
            :src="wedding.mapEmbedUrl"
            title="Bản đồ tư gia nhà trai"
            loading="lazy"
            referrerpolicy="no-referrer-when-downgrade"
            allowfullscreen
          />
          <div class="map-actions">
            <a
              class="btn btn-primary map-link"
              :href="wedding.mapUrl"
              target="_blank"
              rel="noopener"
            >
              Mở Google Maps
            </a>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<style scoped>
.event {
  position: relative;
  overflow: hidden;
  isolation: isolate;
}

.event::before {
  content: '';
  position: absolute;
  inset: 4% 0 auto;
  height: 92%;
  background:
    linear-gradient(135deg, rgba(26, 47, 36, 0.94), rgba(36, 61, 50, 0.9)),
    url('/images/thumb/MIN04755.webp') center / cover;
  z-index: 0;
}

.container {
  position: relative;
  z-index: 1;
  color: var(--ivory);
  padding-block: clamp(2.4rem, 5.5vw, 3.6rem);
  padding-inline: clamp(0.85rem, 2.5vw, 1.35rem);
  border-radius: 28px;
}

.intro .section-label {
  font-size: clamp(0.85rem, 2.2vw, 1rem);
  letter-spacing: 0.18em;
}

.intro .section-title {
  color: var(--ivory);
  font-size: clamp(2.35rem, 7vw, 3.4rem);
  line-height: 1.12;
}

.intro .section-lead {
  color: var(--ivory);
  opacity: 0.9;
  font-size: clamp(1.1rem, 3.2vw, 1.35rem);
  line-height: 1.55;
  max-width: 28rem;
}

.events {
  margin-top: 2rem;
  display: grid;
  gap: 1.15rem;
}

.event-card {
  display: grid;
  gap: 0.95rem;
  padding: 1.1rem 1rem;
  border-radius: 22px;
  background: rgba(247, 243, 236, 0.12);
  border: 1px solid rgba(247, 243, 236, 0.22);
  box-shadow: 0 14px 40px rgba(0, 0, 0, 0.18);
}

.event-card.featured {
  background: linear-gradient(145deg, rgba(247, 243, 236, 0.96), rgba(232, 239, 230, 0.92));
  color: var(--forest);
  border-color: rgba(247, 243, 236, 0.85);
}

.meta {
  display: grid;
  grid-template-columns: auto minmax(0, 1fr);
  gap: 0.85rem;
  align-items: center;
}

.calendar {
  width: 72px;
  border-radius: 14px;
  overflow: hidden;
  text-align: center;
  background: rgba(26, 47, 36, 0.92);
  color: var(--ivory);
  flex-shrink: 0;
}

.event-card.featured .calendar {
  background: var(--forest);
}

.month {
  display: block;
  font-family: var(--font-body);
  font-size: 0.72rem;
  letter-spacing: 0.04em;
  text-transform: uppercase;
  padding: 0.42rem 0.2rem 0.3rem;
  background: rgba(184, 149, 108, 0.95);
  color: #1a2f24;
  font-weight: 600;
}

.day {
  display: block;
  font-family: var(--font-body);
  font-size: 2.05rem;
  font-weight: 700;
  line-height: 1;
  padding: 0.58rem 0 0.65rem;
  letter-spacing: 0;
}

.when {
  min-width: 0;
}

.when-main {
  margin: 0;
  display: flex;
  flex-wrap: wrap;
  align-items: baseline;
  gap: 0.35rem 0.4rem;
  line-height: 1.3;
}

.time {
  font-size: clamp(1.55rem, 5vw, 1.95rem);
  font-weight: 700;
  letter-spacing: 0.02em;
}

.date {
  font-size: clamp(1.05rem, 3.4vw, 1.2rem);
  font-weight: 600;
}

.sep {
  opacity: 0.5;
  font-size: 1.1rem;
}

.lunar {
  margin: 0.3rem 0 0;
  font-size: 0.82rem;
  line-height: 1.4;
  opacity: 0.72;
  font-weight: 500;
}

.body {
  min-width: 0;
  padding-top: 0.15rem;
  border-top: 1px solid rgba(26, 47, 36, 0.1);
}

.event-card:not(.featured) .body {
  border-top-color: rgba(247, 243, 236, 0.18);
}

.badge {
  margin: 0.85rem 0 0;
  font-family: var(--font-display);
  font-size: clamp(1.55rem, 5.5vw, 2.15rem);
  font-weight: 600;
  line-height: 1.2;
  color: var(--gold);
}

.event-card.featured .badge {
  color: var(--forest);
}

.note {
  margin: 0.45rem 0 0;
  font-size: clamp(1rem, 2.8vw, 1.15rem);
  line-height: 1.5;
  opacity: 0.88;
}

.venue-block {
  margin-top: 1.85rem;
  padding-top: 1.6rem;
  border-top: 1px solid rgba(247, 243, 236, 0.18);
  display: grid;
  gap: 1.25rem;
}

.venue span {
  display: block;
  font-size: 0.9rem;
  letter-spacing: 0.14em;
  text-transform: uppercase;
  opacity: 0.75;
  margin-bottom: 0.45rem;
  font-weight: 600;
}

.venue strong {
  font-family: var(--font-display);
  font-weight: 500;
  font-size: clamp(1.7rem, 4.5vw, 2.2rem);
  line-height: 1.25;
}

.venue p {
  margin: 0.55rem 0 0;
  opacity: 0.95;
  max-width: 40rem;
  font-size: clamp(1.1rem, 3.2vw, 1.3rem);
  line-height: 1.55;
  font-weight: 500;
}

.map-wrap {
  display: grid;
  gap: 0.95rem;
}

.map {
  width: 100%;
  height: min(48vw, 300px);
  min-height: 220px;
  border: 0;
  border-radius: 18px;
  background: rgba(0, 0, 0, 0.2);
}

.map-actions {
  display: flex;
  flex-wrap: wrap;
  gap: 0.75rem;
}

.map-link {
  min-height: 52px;
  font-size: 1.05rem;
  padding-inline: 1.5rem;
}

@media (min-width: 420px) {
  .event-card {
    padding: 1.25rem 1.2rem;
    gap: 1.05rem;
  }

  .meta {
    gap: 1rem;
  }

  .calendar {
    width: 84px;
  }

  .month {
    font-size: 0.78rem;
    padding: 0.48rem 0.25rem 0.32rem;
  }

  .day {
    font-size: 2.3rem;
    padding: 0.65rem 0 0.75rem;
  }
}

@media (min-width: 760px) {
  .events {
    grid-template-columns: 1fr 1fr;
    gap: 1.25rem;
  }

  .event-card {
    padding: 1.45rem 1.35rem;
  }

  .calendar {
    width: 92px;
  }

  .day {
    font-size: 2.45rem;
  }

  .map {
    height: 300px;
  }
}
</style>
