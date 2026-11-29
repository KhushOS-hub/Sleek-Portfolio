<script setup>
const about = "Projects"
</script>

<template>
    <div class="border border-black rounded-md p-4 sm:p-6 w-full h-full flex flex-col justify-center">

        <div class="flex-1 text-left min-w-0 flex flex-col justify-center">
            <h2 class="text-base sm:text-lg font-medium text-orange-600">
                {{ about }}
            </h2>

            <ul class="mt-2 space-y-2">
                <li>
                    <a href="" class="text-sm sm:text-base font-medium hover:text-orange-600 transition-colors">Nodus</a>
                    <p class="text-xs sm:text-sm">Built a file transfer system</p>
                </li>
                <li>
                    <a href="" class="text-sm sm:text-base font-medium hover:text-orange-600 transition-colors">AuthMail</a>
                    <p class="text-xs sm:text-sm">Auth api built with type safety of TS</p>
                </li>
                <li>
                    <a href="" class="text-sm sm:text-base font-medium hover:text-orange-600 transition-colors">Portfolio</a>
                    <p class="text-xs sm:text-sm">The one you're viewing rn</p>
                </li>
            </ul>
        </div>

    </div>
</template>
