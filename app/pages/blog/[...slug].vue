<script lang="ts" setup>
const route = useRoute()
const { data: page } = await useAsyncData(route.path, () => {
  return queryCollection('content').path(route.path).first()
})


// const { data } = await useAsyncData(`content-${path}`, () => {
//   return queryContent()
//     .where({ _path: path })
//     .findOne()
// })

console.log(page)
// useHead({ title: page.value.title })
</script>

<template>
  
  <ContentRenderer
    v-if="page"
    :value="page"
    class="prose my-10 mx-auto max-w-7xl"
  />
  <div class="my-8">
    <a 
      v-for="tag in page.meta.tags"
      :key="tag"
      :href="`/blog/tags/${tag}`"
      class="text-sm font-semibold inline-block py-2 px-4 rounded-lg text-gray-100 bg-blue-500 uppercase last:mr-0 mr-4">
      <Icon name="pajamas:label" size="1.5rem" class="text-gray-100 mr-2"/>
      {{ tag }}
    </a>
  </div>

</template>