<script setup>
import { ref, computed, onMounted, onUnmounted } from "vue";
import { activities, asset } from "./data";
import ActivityCard from "./components/ActivityCard.vue";
import Filters from "./components/Filters.vue";
import DesignIcon from "./components/DesignIcon.vue";
const query = ref(""),
  payment = ref("Все"),
  age = ref(""),
  genders = ref(["Мужской", "Женский"]),
  category = ref(""),
  mobileFilters = ref(false);
const hash = ref(location.hash),
  enrollment = ref(null);
function route() {
  hash.value = location.hash;
  window.scrollTo(0, 0);
}
onMounted(() => window.addEventListener("hashchange", route));
onUnmounted(() => window.removeEventListener("hashchange", route));
const selected = computed(() =>
  activities.find((a) => "#/activity/" + a.id === hash.value),
);
const detail = computed(
  () => !!selected.value || hash.value === "#/activity/demo",
);
const isReference = computed(
  () => !selected.value || selected.value.id === "1",
);
const title = computed(() =>
  isReference.value
    ? "Лёгкая атлетика (в Юбилейном мкр.)"
    : selected.value.title + " " + selected.value.subtitle,
);
const item = computed(() => selected.value || activities[0]);
const filtered = computed(() =>
  activities.filter(
    (a) =>
      (a.title + " " + a.subtitle + " " + a.address)
        .toLowerCase()
        .includes(query.value.toLowerCase().trim()) &&
      (payment.value === "Все" ||
        (payment.value === "Бесплатные") === (a.price === "Бесплатно")) &&
      (!age.value || (+age.value >= a.minAge && +age.value <= a.maxAge)) &&
      genders.value.length &&
      (!category.value || category.value === a.title),
  ),
);
const groups = computed(() =>
  [0, 1, 2, 3]
    .map((id) => ({
      id,
      title: id === 0 ? "Силовой спорт" : "Единоборства",
      items: filtered.value.filter((a) => a.group === id),
    }))
    .filter((g) => g.items.length),
);
const mapUrl = computed(
  () =>
    "https://yandex.ru/maps/?text=" +
    encodeURIComponent(
      detail.value ? item.value.address : "Иркутск детские спортивные секции",
    ),
);
const fields = [
  "Обязательные предметы области",
  "Вариативные предметные области",
  "Теория",
  "Практика",
  "Самостоятельная работа",
  "Аттестация",
];
const basic = [
  { year: "первый-второй", total: 252, hours: [15, 10, 5, 216, 2, 4] },
  { year: "третий-четвертый", total: 416, hours: [25, 15, 7, 361, 4, 4] },
  { year: "пятый-шестой", total: 420, hours: [27, 15, 8, 360, 6, 4] },
];
const advanced = [
  { year: "первый-второй", total: 504, hours: [30, 20, 9, 433, 8, 4] },
  { year: "третий-четвертый", total: 588, hours: [35, 23, 10, 506, 10, 4] },
];
</script>
<template>
  <header class="site-header shell">
    <a href="#/" class="brand" aria-label="KidsConnect — каталог">
      <span class="logo"
        ><img
          class="logo-back"
          :src="asset(detail ? '355:419' : '355:782', 'img3')"
          alt="" /><img
          class="logo-front"
          :src="asset(detail ? '355:419' : '355:782', 'img2')"
          alt="" /><img
          class="logo-shade"
          :src="asset(detail ? '355:419' : '355:782', 'imgVector')"
          alt="" /></span
      ><span>KidsConnect</span>
    </a>
  </header>
  <main class="shell main">
    <div class="toolbar">
      <a v-if="detail" class="light-button back" href="#/"
        ><img :src="asset('355:419', 'imgGroup330')" alt="" />Назад</a
      >
      <div v-else class="catalog-tools">
        <label class="search"
          ><img :src="asset('10:82', 'imgSearch1')" alt="" /><input
            v-model="query"
            type="search"
            placeholder="Поиск"
            aria-label="Поиск занятий"
        /></label>
        <div class="tabs" aria-label="Стоимость занятий">
          <button
            v-for="tab in ['Все', 'Платные', 'Бесплатные']"
            :key="tab"
            :aria-pressed="payment === tab"
            :class="{ active: payment === tab }"
            @click="payment = tab"
          >
            {{ tab }}
          </button>
        </div>
      </div>
      <a
        class="light-button map-link"
        :href="mapUrl"
        target="_blank"
        rel="noopener noreferrer"
        >На карте<DesignIcon
          :node="detail ? '355:419' : '10:82'"
          name="imgGroup"
          kind="pin"
      /></a>
    </div>
    <template v-if="!detail">
      <button
        class="filter-toggle light-button"
        :aria-expanded="mobileFilters"
        @click="mobileFilters = !mobileFilters"
      >
        Фильтры
      </button>
      <div class="catalog-layout">
        <div class="results" aria-live="polite">
          <section
            v-for="group in groups"
            :key="group.id"
            class="activity-group"
          >
            <h2>{{ group.title }}</h2>
            <div class="cards">
              <ActivityCard
                v-for="activity in group.items"
                :key="activity.id"
                :activity="activity"
              />
            </div>
          </section>
          <div v-if="!groups.length" class="panel empty">
            <h2>Занятия не найдены</h2>
            <p>Попробуйте изменить запрос или фильтры.</p>
            <button
              class="primary"
              @click="
                query = '';
                payment = 'Все';
                age = '';
                category = '';
                genders = ['Мужской', 'Женский'];
              "
            >
              Сбросить всё
            </button>
          </div>
        </div>
        <Filters
          v-model:age="age"
          v-model:genders="genders"
          v-model:category="category"
          :class="{ 'mobile-open': mobileFilters }"
        />
      </div>
    </template>
    <div v-else class="detail">
      <h1>{{ title }}</h1>
      <section class="panel detail-card">
        <img
          v-if="isReference"
          class="detail-photo"
          :src="asset('355:419', 'imgFrame325', 'png')"
          alt="Дети на старте беговой дорожки"
        />
        <div v-else class="placeholder photo-frame">
          <img :src="item.photo" :alt="item.photoAlt" />
        </div>
        <div class="detail-card-body">
          <div class="card-top">
            <span class="badge outline">Набор открыт</span
            ><span class="badge">{{ item.price }}</span>
          </div>
          <div class="facts">
            <p class="fact">
              <DesignIcon node="355:419" name="imgFrame397" />{{
                item.minAge
              }}–18 лет
            </p>
            <p class="fact">
              <DesignIcon node="355:419" name="imgLayer1" kind="network" />{{
                item.address
              }}
            </p>
            <p class="fact">
              <DesignIcon node="355:419" name="imgGroup" kind="pin" />{{
                item.venue
              }}
            </p>
          </div>
          <button class="primary enroll" @click="enrollment.showModal()">
            Записаться
          </button>
        </div>
      </section>
      <section class="panel group-info">
        <div class="group-column">
          <h2>Группы</h2>
          <p>Этап начальной подготовки</p>
          <p class="fact small">
            <DesignIcon
              node="355:419"
              name="imgEducationCapSvgrepoCom1"
              kind="cap"
            />Петрова Елена Александровна
          </p>
          <p class="fact small">
            <DesignIcon node="355:419" name="imgGroup1" kind="people" />15 из 20
          </p>
          <p class="fact small">
            <DesignIcon node="355:419" name="imgGroup331" kind="goal" />12
            месяцев
          </p>
        </div>
        <div class="group-column">
          <h2>Расписание занятий</h2>
          <p class="fact">
            <DesignIcon node="355:419" name="imgClockTimeIcon1429031" />Пн, Вт,
            Чт, Сб
          </p>
          <div class="schedule">
            <span class="fact"
              ><DesignIcon node="355:419" name="imgClockTimeIcon1429031" />Пн,
              Вт, Чт, Сб</span
            ><span class="time">08:00 - 10:00</span
            ><span class="time">18:00 - 19:30</span>
          </div>
        </div>
      </section>
      <section class="panel description">
        <h2>Описание</h2>
        <p v-if="isReference">
          Легкая атлетика - олимпийский вид спорта, объединяющий беговые виды,
          спортивную ходьбу , технические виды (прыжки и метания), многоборья,
          пробеги (бег по шоссе), кроссы (бег по пересеченной местности).
        </p>
        <p v-else>
          {{ item.title }}. Информация о программе и расписании уточняется в
          {{ item.venue }}.
        </p>
      </section>
      <details v-if="isReference" class="panel program" open>
        <summary>
          <h2>Содержание программы</h2>
          <img :src="asset('355:419', 'imgGroup330')" alt="" />
        </summary>
        <details
          v-for="(level, i) in [basic, advanced]"
          :key="i"
          :open="i === 0"
          class="level"
        >
          <summary>
            {{ i === 0 ? "Базовый" : "Углубленный" }} уровень<img
              :src="asset('355:419', 'imgGroup332')"
              alt=""
            />
          </summary>
          <div class="syllabus">
            <div v-for="year in level" :key="year.year">
              <p>
                {{ i === 0 ? "Базовый" : "Углубленный" }} уровень сложности
                {{ year.year }} год обучения, {{ year.total }} часа.
              </p>
              <ul>
                <li v-for="(field, j) in fields" :key="field">
                  {{ field }} (количество часов − {{ year.hours[j] }});
                </li>
              </ul>
            </div>
          </div>
        </details>
      </details>
    </div>
  </main>
  <footer class="shell photo-credits">
    <details>
      <summary>Авторы фотографий</summary>
      <p>Иллюстративные фотографии видов спорта.</p>
      <p>
        Тяжёлая атлетика:
        <a
          href="https://unsplash.com/photos/man-lifting-barbell-in-gym-zFmorSIqLHw"
          target="_blank"
          rel="noopener noreferrer"
          >Cyan Cooper / Unsplash</a
        >. Пауэрлифтинг:
        <a
          href="https://unsplash.com/photos/person-lifting-barbell-in-gym-vqDAUejnwKw"
          target="_blank"
          rel="noopener noreferrer"
          >Victor Freitas / Unsplash</a
        >.
      </p>
      <p>
        Дзюдо:
        <a
          href="https://commons.wikimedia.org/wiki/File:Beijing_2008-Judo-2777264688.jpg"
          target="_blank"
          rel="noopener noreferrer"
          >Shaon Diwakar</a
        >,
        <a
          href="https://creativecommons.org/licenses/by-sa/2.0/"
          target="_blank"
          rel="noopener noreferrer"
          >CC BY-SA 2.0</a
        >. Борьба:
        <a
          href="https://commons.wikimedia.org/wiki/File:FreestyleWrestling2.jpg"
          target="_blank"
          rel="noopener noreferrer"
          >Jason M. Carter / USMC</a
        >, public domain. Изображения отображаются с кадрированием.
      </p>
    </details>
  </footer>
  <dialog
    ref="enrollment"
    class="enrollment"
    @click="
      (e) => {
        if (e.target === enrollment) enrollment.close();
      }
    "
  >
    <h2>Запись на занятие</h2>
    <p>
      Это учебная версия каталога. Для записи свяжитесь с организацией
      {{ item.venue }}.
    </p>
    <a
      class="primary"
      href="https://posleurokov.ru/irkutsk/61894"
      target="_blank"
      rel="noopener noreferrer"
      >Открыть страницу организации</a
    ><button class="light-button" @click="enrollment.close()">Закрыть</button>
  </dialog>
</template>
