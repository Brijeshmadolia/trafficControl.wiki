Welcome to the trafficControl wiki!

Objective is to Create a Lab to Test TC library : 

docker-compose.yaml creates following containers : 
<div>
<table>
<tr><td>TC-ingress-monitor</td>     <td>Traffic arriving at the source-side network interface</td></tr>
<tr><td>TC-source</td>     <td>Generates traffic.</td></tr>
<tr><td>TC-egress-monitor</td>     <td>Traffic arriving at the sink-side network interface</td></tr>
<tr><td>TC-sink</td>     <td>Receives the forwarded traffic.</td></tr>
<tr><td>TC-UPF</td>     <td>Receives Traffic from TC-Source, applies Linux TC policies and forward traffic.</td></tr>
</table>
</div>
