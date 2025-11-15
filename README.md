# সাধারণ কমান্ড লিস্ট

## 1️⃣ ফাইল ও ডিরেক্টরি সংক্রান্ত

- `ls` → ফোল্ডারের ফাইল/ফোল্ডার দেখার জন্য (Linux/Mac)
- `dir` → Windows PowerShell এ ফাইল/ফোল্ডার দেখার জন্য
- `pwd` → বর্তমানে কোন ডিরেক্টরিতে আছেন তা দেখার জন্য
- `cd <folder>` → ফোল্ডারে প্রবেশ
- `cd ..` → উপরের ফোল্ডারে যাওয়া
- `mkdir <folder>` → নতুন ফোল্ডার তৈরি
- `New-Item <filename> -ItemType File` → Windows PowerShell এ নতুন ফাইল তৈরি
- `touch <filename>` → Linux/Mac এ নতুন ফাইল তৈরি
- `rm <filename>` → ফাইল মুছে ফেলা (Linux/Mac)
- `del <filename>` → Windows PowerShell এ ফাইল মুছে ফেলা
- `rm -r <folder>` → ফোল্ডার এবং সব কনটেন্ট মুছে ফেলা

## 2️⃣ ফাইল দেখার ও এডিট করার কমান্ড

- `cat <filename>` → ফাইলের কনটেন্ট দেখার জন্য
- `type <filename>` → Windows PowerShell এ ফাইলের কনটেন্ট দেখার জন্য
- `code <filename>` → Visual Studio Code এ ফাইল ওপেন
- `notepad <filename>` → Windows এ ফাইল ওপেন ও এডিট

## 3️⃣ ফাইল কপি / মুভ / নাম পরিবর্তন

- `cp <source> <destination>` → Linux/Mac এ ফাইল কপি
- `copy <source> <destination>` → Windows PowerShell এ কপি
- `mv <source> <destination>` → ফাইল মুভ বা rename
- `rename <oldname> <newname>` → Windows এ rename

## 4️⃣ সিস্টেম / প্রসেস

- `echo "Hello World"` → টেক্সট আউটপুট দেখানো
- `clear` → Terminal পরিষ্কার করা (Linux/Mac)
- `cls` → Windows PowerShell পরিষ্কার
- `whoami` → বর্তমান ইউজার দেখানো
- `date` → বর্তমান তারিখ দেখানো
- `time` → বর্তমান সময় দেখানো
- `uptime` → সিস্টেম চালু হওয়ার সময় (Linux/Mac)
- `tasklist` → চলমান প্রোসেস (Windows)
- `top` → Linux/Mac চলমান প্রোসেস দেখা

## 5️⃣ নেটওয়ার্ক

- `ping <domain>` → সার্ভার/সাইট ঠিক আছে কিনা চেক করা
- `ipconfig` → Windows এ IP/Network Info
- `ifconfig` → Linux/Mac এ IP/Network Info
- `curl <url>` → URL থেকে ডেটা দেখা বা ফেচ করা

## 6️⃣ সার্চ / ফাইন্ড

- `grep "<text>" <filename>` → Linux/Mac এ ফাইলের মধ্যে খুঁজে দেখা
- `findstr "<text>" <filename>` → Windows PowerShell এ খোঁজা
- `find <folder> -name "<filename>"` → Linux/Mac এ ফাইল খোঁজা

## 7️⃣ প্যাকেজ / সফটওয়্যার

- `npm -v` → Node.js/npm version চেক
- `node -v` → Node.js version চেক
- `python --version` → Python version চেক
- `pip list` → ইনস্টল করা Python packages দেখানো

## 8️⃣ Miscellaneous

- `man <command>` → Linux/Mac এ কমান্ডের help দেখানো
- `<command> --help` → কমান্ডের help বা options দেখানো
- `history` → আগে চালানো কমান্ড দেখানো (Linux/Mac)
- `Get-History` → Windows PowerShell এ command history দেখানো
