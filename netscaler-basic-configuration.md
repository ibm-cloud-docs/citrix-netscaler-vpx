---

copyright:
  years: 2017, 2026
lastupdated: "2026-12-11"

keywords:

subcollection: citrix-netscaler-vpx

---

{{site.data.keyword.attribute-definition-list}}

# Configuring load balancing on IBM Cloud with Citrix NetScaler VPX
{: #basic-load-balancing-configuration}

Set up basic load balancing on {{site.data.keyword.cloud_notm}} with {{site.data.keyword.vpx_full}} by defining servers, configuring services, and binding services to distribute traffic.
{: shortdesc}

Consider a company that has a basic social community website where users can register for an account that requires no sensitive information. The user can then log in and post pictures of their pets. The company has three web/application servers, and one database server to back them up. The domain and DNS are hosted with IBM Cloud, and because they have a small environment, the NetScaler and web/app servers are all in the same VLAN. This arrangement simplifies things because no further configuration is needed for the NetScaler to set up a basic load balancing policy.

The following procedure is an oversimplified explanation of the traffic flow in this instance:

1. A user enters the URL into their browser.
2. The URL's DNS record points to one of the public VIPs on the NetScaler.
3. The NetScaler receives the traffic on that VIP, and makes note of the traffic's protocol that is being used (HTTP port 80 traffic).
4. The NetScaler then passes that traffic to one of the servers in the server pool, based on the balancing method defined (round robin, persistence IP, and so on).
5. The server then accepts the traffic and the user connects and logs in.

To accomplish this setup, you must configure the NetScaler to handle this traffic. Because the VIP, the DNS server's IP, and the SNIP are already configured, this preexisting configuration simplifies the process.

## Creating servers
{: #create-basic-servers}

In the NetScaler GUI, on the Configuration screen, expand **Traffic Management** on the left side. Expand the subsection titled **Load Balancing**. Then, tell the NetScaler what target servers to include in the load balancing policy, by following this procedure:

1. In Load Balancing, click **Servers**.
2. Click **Add**.
3. Enter the name of the server (for example, Web1).
4. Enter the IP address of the server.
5. Make sure that the **Traffic Domain** field is blank because you are only concerned with using the default traffic domain in this scenario.
6. Enter any comments that you want about this server.
7. Click **Create**.

Repeat this procedure for all servers in the pool.

To keep servers easily identifiable, use a similar naming convention for servers within the same pool (for example, Web1, Web2, Web3, and so on).
{: tip}

## Creating services
{: #create-basic-services}

Next, create your services. You are creating a service for each server that you just entered. The service is what configures the connection between the NetScaler and the servers in the pool. Each service has a name and specifies an IP address, a port, and the type of data that is served.

1. Click **Traffic Management > Load Balancing > Services**.
2. Click **Add**.
3. Create a service for each server that you created earlier, by using the same information.

Next, create a virtual server. The virtual server is a virtual connection between the VIP used for the load-balanced servers and services that you created earlier.

1. Click **Traffic Management > Load Balancing > Virtual Servers**.
2. Click **Add**.
3. In the Name field, enter a name for the virtual server.
4. Select the protocol that you are balancing (HTTP).
5. Ensure that the IP address type is set to IP address. The IP address field is where you enter the VIP that you are using as the entry point for all of your users.
6. Specify the port number. The default value is 80.
7. Click **OK** to create the virtual server.

## Binding services
{: #binf-basic-services}

Now, bind the services that you created to your virtual server.

1. On the Virtual Servers screen, click the **No Load Balancing Virtual Server Service Binding** link.
2. Bind each of the previously created services to the virtual server.
3. Click **Done**.
4. Click the **Refresh** button. The State and Effective State show as green.

With this process, you create a load balancing pool and policy for your website.

To learn more about the configuration of the {{site.data.keyword.vpx_full}} device, see the [Citrix documentation page](https://docs.netscaler.com/){: external}. For further assistance, contact the IBM Cloud Support and sales.
{: note}
