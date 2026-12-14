Welcome to the trafficControl wiki!

Objective is to Create a Lab to Test TC library : 

docker-compose.yaml creates following containers : 
TC-ingress-monitor     - Traffic arriving at the source-side network interface
TC-source              - Generates traffic.
TC-egress-monitor      - Traffic arriving at the sink-side network interface
TC-sink                - Receives the forwarded traffic.
TC-UPF                 - Receives Traffic from TC-Source, applies Linux TC policies and forward traffic.

