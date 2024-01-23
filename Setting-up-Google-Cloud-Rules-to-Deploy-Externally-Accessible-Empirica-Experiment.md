This [DNS migration tutorial](https://blog.mindmeldwithminesh.com/5-steps-to-connect-your-godaddy-domain-to-google-cloud-vms-22f23dba2768) might be useful to some.

1. Go to the [Google Cloud Console](https://console.cloud.google.com) for your project and on the top left, select the project 'Fake News Research Project'.

2. Go to compute engine in the sidebar and you should see the `instance-1` machine (I should rename this but I lose the IP address if I shut it down, and then the website doesn't link correctly to the machine so let's let it be for now).

3. Go to firewall and add a 'Firewall Rule' as shown in the screenshot below

<img width="660" alt="Screenshot 2024-01-22 at 5 40 53 PM" src="https://github.com/Digital-Information-Research-Lab/marketplace-experiments/assets/13250132/db6378f2-7bf3-4a86-be02-02ee2c041b0e">

4. Add a tag to the compute engine instance reflecting this so the network rule applies to them. This step I am actually very confused by because I don't know the difference between tags and labels and how to apply a specific tag. I recall creating tags separately in the GCP console and not actually while deploying compute instances. I would appreciate help with this. For the time being, I just apply the firewall rule to all instances, since the only things we will deploy are cloud compute instances that are public facing, to run the empirica marketplace experiment.

5. Go to GoDaddy and (assuming you have access to MVA's account, or if not please talk to MVA about Products > Domains > Settings > Delegate Access) set up a DNS rule redirecting the A record to your IP address (is it a security loophole to commit this? I am guessing not since the IP is resolvable by a simple `dig` query)

<img width="1327" alt="Screenshot 2024-01-23 at 12 30 14 AM" src="https://github.com/Digital-Information-Research-Lab/marketplace-experiments/assets/13250132/9ec3d30c-d3cb-452e-817e-1db16563c611">



5. ~~pray~~ Test the incoming network connections by enabling observability on the instance to see if ingress and egress is enabled or what's causing it to fail

<img width="1776" alt="Screenshot 2024-01-23 at 12 29 53 AM" src="https://github.com/Digital-Information-Research-Lab/marketplace-experiments/assets/13250132/5e5bcf2c-d86d-4943-98f3-7e747e55be91">

6. Run `ping` and the IP address of the instance to see if you can ping it. If it returns 64 byte ICMP responses, it's up, and if 56, it's down (inaccessible for ingress).

<img width="816" alt="Screenshot 2024-01-23 at 12 33 29 AM" src="https://github.com/Digital-Information-Research-Lab/marketplace-experiments/assets/13250132/0c0207ec-8d07-493c-9213-35b7dce02a98">

7. Your job isn't done. You still have to deploy the server at this IP address and set up a caddy reverse proxy (probably as described in the [Empirica docs](https://docs.empirica.ly/guides/deploying-my-experiment) but maybe stuff fails. I haven't tried it yet). You will see this page even if you have ingress requests because your page isn't up.

<img width="1221" alt="Screenshot 2024-01-23 at 12 35 00 AM" src="https://github.com/Digital-Information-Research-Lab/marketplace-experiments/assets/13250132/45afcfe9-b0f5-4bca-b235-954af87a8270">




