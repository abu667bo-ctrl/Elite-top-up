# Elite-top-up
Diamond top up 
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>FF Diamond Shop | bKash</title>
    <script src="https://cdn.tailwindcss.com"></script>
</head>
<body class="bg-slate-900 text-white font-sans">

    <div class="max-w-md mx-auto p-4">
        <div class="text-center py-6">
            <h1 class="text-3xl font-bold text-yellow-500">DIAMOND TOP-UP</h1>
            <p class="text-gray-400">Direct UID Delivery</p>
        </div>

        <div class="bg-slate-800 p-4 rounded-xl mb-4 border border-slate-700">
            <label class="block text-sm font-medium mb-2">Player UID</label>
            <input type="number" id="playerUID" placeholder="Enter your UID" 
                class="w-full bg-slate-900 border border-slate-600 p-3 rounded-lg focus:outline-none focus:ring-2 focus:ring-yellow-500">
        </div>

        <div class="grid grid-cols-2 gap-3 mb-6">
            <div onclick="select(115, 85)" class="pkg cursor-pointer bg-slate-800 p-4 rounded-xl text-center border border-slate-700 hover:border-yellow-500 transition">
                <p class="text-lg font-bold">115 💎</p>
                <p class="text-yellow-500 font-semibold">৳ 85</p>
            </div>
            <div onclick="select(240, 180)" class="pkg cursor-pointer bg-slate-800 p-4 rounded-xl text-center border border-slate-700 hover:border-yellow-500 transition">
                <p class="text-lg font-bold">240 💎</p>
                <p class="text-yellow-500 font-semibold">৳ 180</p>
            </div>
        </div>

        <button onclick="pay()" class="w-full bg-[#E2136E] (bKash color) hover:bg-pink-700 text-white font-bold py-4 rounded-xl shadow-lg transition flex items-center justify-center">
            Pay with bKash
        </button>

        <p id="status" class="mt-4 text-center text-sm text-gray-400"></p>
    </div>

    <script>
        let selectedAmount = 0;
        function select(qty, price) {
            selectedAmount = price;
            // Highlight selection
            document.querySelectorAll('.pkg').forEach(el => el.classList.remove('border-yellow-500'));
            event.currentTarget.classList.add('border-yellow-500');
        }

        function pay() {
            const uid = document.getElementById('playerUID').value;
            if(!uid) return alert("Please enter UID first!");
            if(selectedAmount === 0) return alert("Select a package!");
            
            document.getElementById('status').innerText = "Connecting to bKash API...";
            // In a real site, this redirects to your bKash payment gateway
            alert("Redirecting to bKash for ৳" + selectedAmount + "\nUID: " + uid);
        }
    </script>
</body>
</html>
