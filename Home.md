Welcome to the Camera_Vehicle wiki!<br>
This is based on a project from random nerds: [[Random Nerds CAM Robot|https://randomnerdtutorials.com/esp32-cam-car-robot-web-server/]]<br>
This project will add infra-red emitters and change to mecanum wheels<br>
<hr>
<h1>Parts</h1>
<ul>
<li>[[esp32 on amazon|https://www.amazon.com/dp/B09BC5CNHM?ref=ppx_yo2ov_dt_b_product_details&th=1]] $16</li>
<li>[[car|https://www.amazon.com/dp/B0CBRBCFMZ?ref=ppx_yo2ov_dt_b_product_details&th=1]],$28 (it would be nice to fabricate the aluminum frame),
</li>
<li>[[Dual Motor H-Bridge|https://www.amazon.com/dp/B0C5JCF5RS?psc=1&ref=ppx_yo2ov_dt_b_product_details]] $2.50, [[H-Bridge wiring instructions|https://drive.google.com/drive/mobile/folders/1QGnJ-AGEsM8O2Brwz9tGsl7_k-aP_ChV?usp=sharing&pli=1]]</li>
<li>[[FreeNove pcb, and Arduino pcb for led emitter/receiver |ESP32 CAM Vehicle PCB]]</li>
</ul>
<h1>Curiculum</h1>
<Table border="2px solid">
<tr><th>Day</th><th>Part</th><th>Description</th></tr>
<tr><td>1</td><td>[[esp32|https://www.amazon.com/dp/B09BC5CNHM?ref=ppx_yo2ov_dt_b_product_details&th=1]]</td><td>Load Software to allow you to view the camera from a phone on a wifi network</td></tr>
<tr><td>2</td><td>[[car|https://www.amazon.com/dp/B0CBRBCFMZ?ref=ppx_yo2ov_dt_b_product_details&th=1]]</td><td>Assemble</td></tr>
<tr><td>3</td><td>[[Dual Motor H-Bridge|https://www.amazon.com/dp/B0C5JCF5RS?psc=1&ref=ppx_yo2ov_dt_b_product_details]] and power supply</td><td>Assembly</td></tr>
<tr><td>4</td><Td>car</td><td>Final motor wiring and testing</td></tr>
<Tr><td>5</td><td>Infra-red emitter and receiver</td><td>Connect the emitter/receiver</td></tr>
<tr><td>6</td><td>Test mecanum car with led emitter/receiver</td></tr>
<Tr><Td>7?</td><td>Integrate ir infra-red emitter with network server running on a raspberry pi</td></tr>
</table>
<p>
<h1>TroubleShooting</h1>
<Table border="2px solid">
<tr><th>Issue</th><th>Description</th><th>Solution</th></tr>
<tr><td>Video Lag</td><td>When viewing the screen from a browser, significant lag is observed</td><td>Create a hotspot on your phone, have the esp32 log in to the hotspot, view the camera by opening a browser on your phone and typing in the ip-address of the esp32 (visible on the serial stream)</td></tr>
<Tr><td>h-bridge incorrect output</td><td>Check digital inputs are correctly connected</td><td>When the pwm outputs from the esp32 are not connected correctly to the h-bridge, output of the h-bridge is incorrect</td></tr>
</table>
<H1>Pages</H1>
[[Code|ESP32 Cam Vehicle Code]]<br>
[[Control Motors|Dual Motor HDrive]]<br>
