# Hyprupld.sh 
Originally named Hyprupld.sh this script is what caused this repo to be made  
This will ask you for your image host key (From either e-z.gg or guns.lol)  
Once setup it will take screenshots as expected but then send them off to guns and give you a link when responded to  
You will get a notification when it has copied the link to your clipboard for you  

## Custom URL Setup  
### INFORMATION  
I am using Guns.lol.sh as an example, these instructions should be similar for all scripts  

The script supports CUSTOM URLS which in this case will be explained with Cloudflare as your DNS  
Setting up a domain on Cloudflare is free to do but you still have to pay for the domain itself  
> This is on a yearly basis so domains are rented on a yearly subscription  
> You can get domains very cheaply on NameCheap or you can get them on Cloudflare  
> For the sake of this I will assume you already have a domain you wish to use  

### Cloudflare Setup  
You will want to visit your Cloudflare Dashboard and go to your Domain's DNS settings  
> We need to setup a proxy entry for this to work  

For the DNS record you want to have an A record with the IP set to `192.0.2.1` as this is Cloudflare's placeholder  
This is how your DNS record should look like  
![image](https://github.com/user-attachments/assets/d5b1ccb8-d41a-4dfc-ac3c-96d4838649c4)  
You will then want to visit Page Rules which can be found in the sidebar under Rules  
> It will be the 2nd to last item listed  

Create a Page Rule set to Forwarding URL so that you can then redirect your custom domain to guns  
> This is so that your domain will reflect guns like a perfect mirror for image hosting  

Then follow the example below making sure to set the URL to the URL you wish to use after which press Deploy to activate it  
![image](https://github.com/user-attachments/assets/b6ce665c-62ff-4605-bfb2-d160174249c6)
You can repeat these Cloudflare steps for as many domains as you'd like as we have support for MULTIPLE domains picked at random  

## Editing Hyprupld.sh for Custom Domain use  
Open Hyprupld.sh in your favorite editor and go to line 223, you will only be modifying from there and below  
Uncomment `url_list` and each line with it (lines 223 to 226)  
![image](https://github.com/user-attachments/assets/a084a181-bc23-4498-ad83-aa02a765c8b4)
In the `url_list` you want to replace guns.website.lol with the domain you setup on Cloudflare  
> Make a new entry for each domain if you have more than once, otherside make sure there is only one entry in the list  

Uncomment lines 232, 233, 236, and 239 while commenting out line 240  
> Commenting out line 240 is done so that it only notifies you of the custom domain not the guns provided URL  

Your script should look more like this now, of course the placeholder domains changed to your custom domains  
![image](https://github.com/user-attachments/assets/edd0250b-b582-4b72-98ad-e7c67ba5df19)  
The last step is to go onto your Image Host and setting your domain from them  
![image](https://github.com/user-attachments/assets/7bfc3068-5b1f-456c-9cbc-ea594a56793b)  
Once you have finished all of these steps you will be given your custom url as your guns image link!