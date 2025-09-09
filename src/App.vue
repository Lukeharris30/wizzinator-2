<script setup lang="ts">
import { ref, onMounted, watch, nextTick } from "vue"
import Mountain from './components/Mountain.vue'
import Road from './components/Road.vue'
import RidePicker from "./components/RidePicker.vue";

const currentStep = ref(1);
const goingUp = ref(true)
function nextStep() {
	if (currentStep.value < steps.value) {
		goingUp.value = true
		currentStep.value++;
	}
}
function previousStep() {
	if (currentStep.value > 1) {
		goingUp.value = false
		currentStep.value--
	}
}
const steps = ref(0)
onMounted(() => {
	steps.value = document.querySelectorAll('.step-content').length
})
const udh = ref(false)
const mountainOrRoad = ref('Road')
const OnexorTwox = ref('')

watch(mountainOrRoad, async (old, newv) => {
	await nextTick()
	steps.value = document.querySelectorAll('.step-content').length
	currentStep.value = 1
	console.log(steps.value)
})
</script>

<template>
	<div>
		<RidePicker v-model:mountain-or-road="mountainOrRoad" />
		<section class=" min-h-screen">
			<div class="flex flex-col m-auto w-3/4 justify-around align-center h-dvh" >
				<component :is="mountainOrRoad  === 'Road' ? Road : Mountain" :steps="steps" :going-up="goingUp" :currentStep="currentStep"/>
				<div class="flex flex-row justify-between">
					<TransitionGroup enter-from-class="opacity-0" leave-to-class="opacity-100" enter-active-class="ease-linear duration-300" leave-active-class="ease-liner duration-300">
					<button key="prev" class="prev text-2xl  hover:bg-sky-700 opacity-100 " v-show="currentStep > 1"
						@click="previousStep">&#x2190;</button>
					<button key="next" class="next text-2xl px-8 opacity-100 bg-sky-100 justify-self-end" v-show="currentStep < steps"
						@click="nextStep">&#x2192;</button>
					</TransitionGroup>
				</div>
			</div>
		</section>
		<!-- <pre>
		udh{{udh}}
		oneBy? {{OnexorTwox }}
	</pre> -->
	</div>
</template>
<style>
.next {
	margin-left: auto;
}
.prev {
	margin-right: auto;
}

.fade-enter-active, .fade-leave-active{
	transition: all .9s ease;
}
.fade-leave-active{
	position: absolute;
}
.fade-enter-from{
	opacity: 0;
}
.fade-leave-to{
	opacity: 0;
}

</style>

