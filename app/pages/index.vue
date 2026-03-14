<template>
	<section>
		<h1 class="text-5xl font-bold mt-20">Hello, This is a Nuxt Content Demo</h1>
		<p class="text-base text-gray-900 p-2 italic">This will port to other projects</p>
	</section>
	<section class="flex flex-col md:flex-row">
		<div class="md:w-3/4">
			<h2 class="text-3xl font-bold mt-8">The Story So Far</h2>
			<p class="text-lg py-2">Lorem ipsum dolor sit amet consectetur adipisicing elit. Laudantium nulla vero nostrum quod eius, ipsa voluptatem itaque praesentium ullam illo labore consequatur alias sit dignissimos.</p>
			<p class="text-lg py-2">Lorem ipsum dolor sit, amet consectetur adipisicing elit. Exercitationem vel consequatur facilis ipsum assumenda. Non cum odit aspernatur eum at repellendus beatae rem explicabo officia harum, perferendis ab, laboriosam saepe!</p>
			<p class="text-lg py-2">Lorem ipsum, dolor sit amet consectetur adipisicing elit. Delectus animi quibusdam aspernatur culpa. Error nisi facilis et quae explicabo ratione.</p>
		</div> 
		<img src="../assets/brickWall.jpg" alt="a brick wall" class="w-1/2 md:max-w-sm p-8 mx-auto">
	</section>
	<section>
		<h2 class="text-3xl font-bold mt-8">Latest Posts</h2>
		<div class="grid md:grid-cols-3 gap-10">
			<Post :posts="currentPosts"/>
		</div>
		
	</section>

</template>


<script setup>
const {data: currentPosts} = await useAsyncData('all-posts', () => {
	return queryCollection('content')
	.order('date', 'DESC')
	.limit(2)
	.all()
	
})

console.log(currentPosts)
</script>