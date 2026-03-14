<script setup>

const {data: posts} = await useAsyncData('all-posts', () => {
	return queryCollection('content').all()
})
console.log(posts)
</script>

<template>
	<h1 class="text-3xl my-8">Blog Posts</h1>
	<section class="grid md:grid-cols-3 gap-10 mt-10">
		<Post :posts="posts"/>
	</section>
</template>