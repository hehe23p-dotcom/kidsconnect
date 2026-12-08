<script setup>
import { ref } from "vue";
import { asset, categories } from "../data";
defineProps({ age: String, genders: Array, category: String });
const emit = defineEmits(["update:age", "update:genders", "update:category"]);
const open = ref([0, 1]);
function toggle(i) {
  open.value = open.value.includes(i)
    ? open.value.filter((x) => x !== i)
    : [...open.value, i];
}
function genderChange(value, checked, genders) {
  emit(
    "update:genders",
    checked ? [...genders, value] : genders.filter((x) => x !== value),
  );
}
</script>
<template>
  <aside class="filters">
    <h2>Фильтры</h2>
    <div class="filter-panel panel">
      <label for="age" class="filter-label">Возраст</label>
      <div class="select-wrap">
        <select
          id="age"
          :value="age"
          @change="emit('update:age', $event.target.value)"
        >
          <option value="">Любой</option>
          <option v-for="n in 18" :key="n" :value="String(n)">
            {{ n }} лет
          </option></select
        ><img :src="asset('10:5956', 'imgChevronDown1')" alt="" /><img
          class="select-line"
          :src="asset('10:5956', 'imgLine1')"
          alt=""
        />
      </div>
      <fieldset>
        <legend>Пол</legend>
        <div class="gender-options">
          <label
            v-for="gender in ['Мужской', 'Женский']"
            :key="gender"
            class="checkbox"
            ><input
              type="checkbox"
              :checked="genders.includes(gender)"
              @change="genderChange(gender, $event.target.checked, genders)"
            /><span
              ><img
                v-if="genders.includes(gender)"
                :src="asset('10:5956', 'imgCheck')"
                alt="" /></span
            >{{ gender }}</label
          >
        </div>
      </fieldset>
      <p class="filter-label">Каталог</p>
      <div v-for="(item, i) in categories" :key="item" class="category">
        <button
          class="category-button"
          :aria-expanded="open.includes(i)"
          @click="toggle(i)"
        >
          <span
            >{{ item }} <em v-if="i < 2">{{ i === 0 ? 3 : 2 }}</em></span
          ><img
            :class="{ up: open.includes(i) }"
            :src="asset('10:5956', 'imgChevronDown1')"
            alt=""
          />
        </button>
        <div v-if="open.includes(i)" class="subcategories">
          <template v-if="i < 2"
            ><button
              v-for="(name, j) in i === 0
                ? ['Тяжелая атлетика', 'Пауэрлифтинг']
                : ['Вольная борьба', 'Дзюдо']"
              :key="name"
              :class="{ selected: category === name }"
              @click="emit('update:category', category === name ? '' : name)"
            >
              •&nbsp; {{ name }} <em>{{ i === 0 && j === 0 ? 3 : 1 }}</em>
            </button></template
          >
          <p v-else>Занятий пока нет</p>
        </div>
      </div>
      <button
        v-if="category || age || genders.length !== 2"
        class="reset"
        @click="
          emit('update:category', '');
          emit('update:age', '');
          emit('update:genders', ['Мужской', 'Женский']);
        "
      >
        Сбросить фильтры
      </button>
    </div>
  </aside>
</template>
