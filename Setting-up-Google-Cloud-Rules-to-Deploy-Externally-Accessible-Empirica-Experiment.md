1. Go to the [Google Cloud Console](https://console.cloud.google.com) for your project and on the top left, select the project 'Fake News Research Project'.

2. Go to compute engine in the sidebar and you should see the `instance-1` machine (I should rename this but I lose the IP address if I shut it down, and then the website doesn't link correctly to the machine so let's let it be for now).

3. Go to firewall and add a 'Firewall Rule' as shown in the screenshot below

<img width="660" alt="Screenshot 2024-01-22 at 5 40 53 PM" src="https://github.com/Digital-Information-Research-Lab/marketplace-experiments/assets/13250132/db6378f2-7bf3-4a86-be02-02ee2c041b0e">

4. Add a tag to the compute engine instance reflecting this so the network rule applies to them.

5. ~~pray~~ Test the incoming network connections by enabling observability on the instance to see if ingress and egress is enabled or what's causing it to fail

6. Run `ping` and the IP address of the instance to see if you can ping it. If it returns 64 byte ICMP responses, it's up, and if 56, it's down (inaccessible for ingress).