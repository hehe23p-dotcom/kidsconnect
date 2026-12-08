<script setup>
import DesignIcon from "./DesignIcon.vue";
defineProps({ activity: Object });
</script>
<template>
  <article class="activity panel">
    <div class="placeholder photo-frame">
      <img
        :src="activity.photo"
        :alt="activity.photoAlt"
        loading="lazy"
        decoding="async"
      />
    </div>
    <div class="activity-body">
      <div class="card-top">
        <h3>
          {{ activity.title }}<br v-if="activity.subtitle" /><span>{{
            activity.subtitle
          }}</span>
        </h3>
        <div class="badges">
          <span v-if="activity.trial" class="badge outline"
            >Первое бесплатно</span
          ><span class="badge">{{ activity.price }}</span>
        </div>
      </div>
      <div class="card-bottom">
        <div class="facts">
          <p class="tag">#{{ activity.tag }}</p>
          <p class="fact">
            <DesignIcon :node="activity.node" name="imgFrame397" />{{
              activity.minAge
            }}–18 лет
          </p>
          <p class="fact">
            <DesignIcon
              :node="activity.node"
              name="imgLayer1"
              kind="network"
            />{{ activity.address }}
          </p>
          <p class="fact">
            <DesignIcon :node="activity.node" name="imgGroup" kind="pin" /><a
              href="https://posleurokov.ru/irkutsk/61894"
              target="_blank"
              rel="noopener noreferrer"
              >{{ activity.venue }}</a
            >
          </p>
          <div class="schedule">
            <span class="fact"
              ><DesignIcon
                :node="activity.node"
                name="imgClockTimeIcon1429031"
              />Пн, Ср, Пт</span
            ><span v-for="time in activity.times" :key="time" class="time">{{
              time
            }}</span>
          </div>
        </div>
        <a class="primary more" :href="'#/activity/' + activity.id"
          >Подробнее</a
        >
      </div>
    </div>
  </article>
</template>
