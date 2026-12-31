Option 1: 
open it directly

bash
cd ~/Downloads
firefox phishing-email-detector.html

Option 2: 
run it on a local web server 

bash
mkdir -p ~/phishing-detector
cp ~/Downloads/phishing-email-detector.html ~/phishing-detector/index.html
cd ~/phishing-detector
python3 -m http.server 8000 --bind 127.0.0.1

Then visit http://127.0.0.1:8000

press Ctrl+C in the terminal to stop the server. The --bind 127.0.0.1 part keeps it visible only to your own machine.
