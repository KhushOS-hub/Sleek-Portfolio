<script setup>
const about = "About"
const author = "Hey, I'm Kushagra Gupta, a software developer from India who loves building, creating, and exploring new ideas. I believe in constant growth and making things that matter. And as Almight said to deku Young Man, You too can become a Hero."
</script>

<template>
    <div class="border border-black rounded-md p-4 sm:p-6 w-full h-full flex flex-col justify-center">

        <div class="flex-1 text-left min-w-0 flex flex-col justify-center">
            <h2 class="text-base sm:text-lg font-medium text-orange-600">
                {{ about }}
            </h2>

            <p class="mt-1 text-xs sm:text-sm leading-relaxed">
                {{ author }}
            </p>
        </div>

    </div>
</template>
