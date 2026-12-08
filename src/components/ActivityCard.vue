<script setup>
import { asset } from "../data";
import DesignIcon from "./DesignIcon.vue";
defineProps({ activity: Object });
</script>
<template>
  <article class="activity panel">
    <div class="placeholder"><img :src="asset(activity.node, 'imgGroup330')" alt="" /></div>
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
        <a v-if="activity.id === '1'" class="primary more" href="#/activity/1">Подробнее</a><button v-else type="button" class="primary more">Подробнее</button>
      </div>
    </div>
  </article>
</template>

