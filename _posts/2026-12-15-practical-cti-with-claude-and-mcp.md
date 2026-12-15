---
full_title: "Practical Cyber Threat Intelligence with Claude and MCP"
description: "A beginner-friendly, hands-on tutorial on integrating Claude Desktop with the NetAPI MCP server to perform cyber threat intelligence investigations using natural language."
date: "2026-12-15"
coverImage: "claude-netapi-mcp-connected.png"
layout: post
tags:
- Beginner
- Artificial-Intelligence
- Gen-AI
- Generative-AI
- LLM
- MCP
- Claude
- Anthropic
- NetAPI
- Security
- Threat-Intelligence
- CTI
- Windows
- Tutorial
sitemap:
    lastmod: 2026-12-15
---

## Introduction

The emergence of Generative AI (GenAI) and Large Language Models (LLMs) has opened up several interesting opportunities in the Cyber Security domain. From assisting Security Operations Center (SOC) analysts with incident investigations to analyzing security logs, generating reports, and enriching threat intelligence, there is a wide range of practical use cases for these technologies.

One of the challenges of leveraging LLMs in Cyber Security is providing them with access to relevant and up-to-date data. Consider a simple scenario where a SOC analyst comes across a suspicious domain during an investigation. While an LLM can assist the analyst in understanding the potential threats associated with the domain, it would benefit from access to external threat intelligence sources to retrieve and analyze the latest information available about it.

This is where the Model Context Protocol (MCP) comes into the picture. MCP is an open standard that enables AI applications to interact with external data sources, tools, and systems in a _standardized_ manner.

In this tutorial, we will learn how to integrate [Claude](https://claude.com/), an AI assistant developed by Anthropic, with the MCP server provided by [NetAPI](https://netapi.com/), a platform that provides domain, IP address, and internet infrastructure intelligence.

Our objective is to leverage this integration to perform practical Cyber Threat Intelligence (CTI) investigations using natural language. We will explore several use cases, including domain and IP address reputation analysis, newly registered domain analysis, and potential brand impersonation investigations. Furthermore, we will attempt to understand how Claude leverages the tools exposed by the MCP server to retrieve information and respond to our queries.

The interesting aspect of this tutorial? We will accomplish all of this without writing a single line of code :)

## Model Context Protocol (MCP)

### What is MCP?

According to the official [Model Context Protocol documentation](https://modelcontextprotocol.io/docs/2026-07-28/getting-started/intro):

> MCP (Model Context Protocol) is an open-source standard for connecting AI applications to external systems.

The documentation draws an interesting analogy between MCP and USB-C. Just as USB-C provides a common interface for connecting electronic devices, MCP provides AI applications with a common interface for interacting with external data sources, tools, and systems.

Consider an AI application that needs to interact with a database, a Threat Intelligence Platform (TIP), and a Security Information and Event Management (SIEM) platform. Traditionally, this would involve developing individual integrations with each of these systems, taking into consideration their respective REST APIs, authentication mechanisms, request parameters, and response structures.

With MCP, the AI application can leverage a standardized protocol to discover and interact with capabilities exposed by these systems through their respective MCP servers.

It is important to note that MCP does not necessarily replace REST APIs. An MCP server may leverage REST APIs, databases, local files, or other mechanisms to interact with the underlying systems.

### MCP Architecture

According to the official [MCP Architecture documentation](https://modelcontextprotocol.io/docs/2026-07-28/learn/architecture), MCP follows a client-server architecture.

Let us understand the three primary components of this architecture:

- **MCP Host:** The AI application that manages one or more MCP clients, controls their access to external systems, and coordinates how the capabilities exposed by MCP servers are made available to the LLM. Claude Desktop, which we will use in this tutorial, is an example of an MCP host.
- **MCP Client:** A component managed by the MCP host that handles communication with an individual MCP server. When interacting with multiple MCP servers, the host manages a separate MCP client for each server.
- **MCP Server:** An application or service that makes data and functionality available to MCP clients. An MCP server can run locally on the user's machine or be hosted remotely.

![High-Level MCP Architecture](/assets/images/mcp-simple-architecture-diagram.png)

*Source: [Official Model Context Protocol documentation](https://modelcontextprotocol.io/docs/2026-07-28/getting-started/intro)*

The above diagram illustrates how different AI applications can leverage MCP as a standardized protocol to interact with a variety of external data sources and tools.

MCP defines three core server capabilities (also referred to as *primitives*):

- **Tools:** Functions that can be invoked to perform specific operations. In the context of Cyber Security, examples include checking the reputation of an IP address, querying a SIEM platform, or retrieving vulnerability information.
- **Resources:** Information that can be retrieved to provide additional context to the AI application. Examples include security policies, incident response runbooks, and threat intelligence records.
- **Prompts:** Predefined, reusable templates that help structure interactions with an LLM. An example would be a template for performing a threat intelligence investigation.

For the purpose of this tutorial, we will primarily focus on *tools*. We will explore how Claude discovers and invokes the tools exposed by an MCP server based on the questions we ask in natural language.

### The Role of MCP in Cyber Security

One of the interesting aspects of working in a Security Operations Center (SOC) is the sheer volume and variety of data available across different security tools and platforms.

Consider a scenario where a SOC analyst comes across a suspicious domain during a security incident investigation. To investigate the domain, the analyst may want to answer the following questions:

- Is the domain associated with any known malicious activity?
- When was the domain registered?
- What IP addresses and DNS infrastructure are associated with the domain?
- Are there any recently registered domains with similar names?
- Could the domain potentially be associated with a phishing campaign?

To answer these questions, the analyst may need to leverage multiple threat intelligence sources, perform individual lookups, and correlate the information gathered from each source.

Now, what if we could perform these activities simply by asking questions in natural language?

This is an interesting application of MCP in the Cyber Security domain. By making the capabilities of threat intelligence platforms available to an AI application through MCP servers, we can enable the application to retrieve information from these platforms and leverage an LLM to analyze and consolidate the findings.

Of course, the applicability of MCP extends well beyond Cyber Threat Intelligence (CTI). Some other interesting use cases in the Cyber Security domain include:

- Security incident investigation and triage.
- Threat hunting across multiple security data sources.
- Vulnerability analysis and prioritization.
- Security posture assessment.
- SOC reporting.

The extent to which we can accomplish these activities depends on the capabilities exposed by the respective MCP servers, the permissions granted to the AI application, and the quality of the underlying data.

It is equally important to validate the findings generated by the LLM, particularly when they are used to support decisions such as blocking a domain or escalating a security incident.

For this tutorial, we will explore the application of MCP in Cyber Threat Intelligence by leveraging the MCP server provided by NetAPI.

## NetAPI

### What is NetAPI?

[NetAPI](https://netapi.com/) is a platform that provides domain name, DNS, WHOIS, and internet infrastructure data through a variety of datasets, web-based lookup tools, and APIs.

I recently came across NetAPI when a member of their team reached out to me regarding one of my earlier blog posts - [Pandas Data Analysis Tutorial: Ransomware Tracker](https://diaryofarjun.com/blog/practical-python-pandas). Given that Ransomware Tracker is no longer operational, they introduced me to NetAPI's freely available feed of compromised domains as an alternative dataset for readers interested in experimenting with Cyber Threat Intelligence data.

![NetAPI Homepage](/assets/images/netapi-homepage.png)

Some of the interesting datasets and capabilities provided by NetAPI include:

- [Compromised Domains](https://netapi.com/compromised-urls/) - A regularly updated feed of domains associated with phishing, malware, and related infrastructure.
- [Compromised IP Addresses](https://netapi.com/compromised-ips/) - A feed of IP addresses associated with malicious network activity.
- [Domain Datasets](https://netapi.com/datasets-all-domains/) - Domain datasets containing information such as DNS records, registration details, and associated IP addresses.
- Newly Registered Domains - Lists of recently observed domain names, which can be valuable for identifying potential brand impersonation and phishing campaigns.
- [Domain Registrar Abuse Report](https://netapi.com/research/registrar-abuse/) - Statistics on the prevalence of compromised domains across different domain registrars.
- Domain popularity rankings and statistics associated with Top-Level Domains (TLDs), domain registrars, and DNS providers.

The compromised domain and IP address feeds are freely available under the Creative Commons Attribution 4.0 (CC BY 4.0) licence.

From a Cyber Security perspective, these datasets can be leveraged for a variety of activities, including threat intelligence enrichment, Indicator of Compromise (IoC) analysis, threat hunting, brand monitoring, and investigations involving suspicious internet infrastructure.

While exploring NetAPI and its capabilities, I came across another interesting feature - its MCP server.

### NetAPI MCP Server

NetAPI provides a remotely hosted [MCP server](https://netapi.com/help/mcp/) that enables MCP-compatible AI applications such as Claude to interact with its underlying datasets and services.

Traditionally, to programmatically interact with NetAPI, we could leverage its [REST API](https://netapi.com/help/api/). This would involve identifying the relevant API endpoints, constructing HTTP requests, supplying the required parameters, and parsing the responses.

By leveraging the NetAPI MCP server, we can make several of these capabilities available to an AI application without having to develop our own API integration.

According to the official [NetAPI MCP Server documentation](https://netapi.com/help/mcp/), the following tools are available through the public MCP endpoint at the time of writing this tutorial:

| MCP Tool             | Description                                                                              |
|----------------------|------------------------------------------------------------------------------------------|
| `check_compromised`  | Check a domain or IP address against NetAPI's compromised indicator feeds.               |
| `search_new_domains` | Search for recently registered domains containing a specified keyword.                   |
| `tld_stats`          | Retrieve domain registration, growth, and abuse statistics for a Top-Level Domain (TLD). |
| `domain_rank`        | Retrieve the popularity ranking of a domain.                                             |
| `registrar_info`     | Retrieve statistics and abuse-related information associated with a domain registrar.    |
| `dns_provider_info`  | Retrieve statistics associated with a DNS provider.                                      |
| `top_websites`       | Retrieve popular websites for a specified country.                                       |
| `top_1m`             | Retrieve a subset of NetAPI's top one million domains.                                   |
| `list_zones`         | Retrieve information about the domain zones monitored by NetAPI.                         |

NetAPI provides two endpoints for connecting to its MCP server:

| Access Type                     | MCP Server URL                      |
|---------------------------------|-------------------------------------|
| Public (without authentication) | `https://mcp.netapi.com/mcp/public` |
| Authenticated                   | `https://mcp.netapi.com/mcp`        |

For the purpose of this tutorial, we will leverage the public MCP endpoint. This allows us to experiment with the available tools without creating a NetAPI account or obtaining an API token.

Additional capabilities and higher request limits are available depending on the type of NetAPI account and subscription. Please refer to the [official documentation](https://netapi.com/help/mcp/) for more information on the available tools, authentication mechanisms, and request limits.

The source code of the NetAPI MCP server is also available on [GitHub](https://github.com/coderockers/netapi-mcp) under the MIT licence.

## Solution Architecture

For the purpose of this tutorial, we will install Claude Desktop on a Windows machine and integrate it with the remotely hosted NetAPI MCP server.

![Solution Architecture - Claude and NetAPI MCP](/assets/images/claude-netapi-mcp-architecture.png)

The primary components of our solution are:

- **Claude Desktop:** The application installed on our local machine through which we will interact with Claude and configure the NetAPI MCP connector.
- **Anthropic Cloud Infrastructure:** Responsible for processing our prompts using the LLM and managing communication with the remote MCP server.
- **NetAPI MCP Server:** A remotely hosted MCP server that exposes tools for interacting with NetAPI's underlying data and services.
- **NetAPI Data and Services:** The underlying intelligence sources, including compromised domains, compromised IP addresses, newly registered domains, and internet infrastructure statistics.

Let us consider a simple example to understand how these components interact with each other. Assume that we submit the following prompt to Claude:

> Check whether the domain example.com is listed in NetAPI's compromised domain feed.

At a high level, the following sequence of activities would take place:

1. We submit the prompt through Claude Desktop.
2. Claude processes the prompt and identifies an appropriate tool exposed by the NetAPI MCP server (in this case, `check_compromised`).
3. Subject to the configured tool permissions and any required user approval, the tool is invoked through MCP, with the domain name supplied as an input parameter.
4. The NetAPI MCP server queries the underlying NetAPI service and returns the result.
5. Claude interprets the result and generates a response in natural language.
6. The response is presented to us through Claude Desktop.

What is particularly interesting about this architecture is that we do not need to develop our own integration with the NetAPI REST API or deploy and maintain an MCP server ourselves.

According to the [Claude documentation on remote MCP connectors](https://support.claude.com/en/articles/11175166-get-started-with-custom-connectors-using-remote-mcp), connections to remote MCP servers originate from Anthropic's cloud infrastructure rather than from the user's local machine.

Hence, for our implementation, we simply need to configure the remote MCP connector using the public endpoint provided by NetAPI.

## Pre-requisites

- A Windows machine
  > For the purpose of this tutorial, I will be using a laptop running Windows 11 (64-bit).
  >
  > Claude Desktop is also available for macOS and Linux. Please refer to the [official Claude Desktop documentation](https://support.claude.com/en/articles/10065433-install-claude-desktop) for information on supported operating systems and system requirements.

- [Claude Desktop](https://claude.com/download)

- A [Claude](https://claude.ai/) account
  > A free Claude account is sufficient for the purpose of this tutorial. According to the [official Claude documentation](https://support.claude.com/en/articles/11175166-get-started-with-custom-connectors-using-remote-mcp), remote MCP connectors are available to users on both free and paid plans. However, users on the free plan are limited to one custom connector.

- Access to the [NetAPI MCP Server](https://netapi.com/help/mcp/)
  > As discussed earlier, we will be leveraging the public MCP endpoint (`https://mcp.netapi.com/mcp/public`), which does not require a NetAPI account or an API token.

- An active Internet connection.

Unlike implementations involving locally hosted MCP servers, our implementation does not require the installation of additional software or runtimes such as Python, Node.js, or Docker.

Furthermore, no programming knowledge or prior experience with MCP is required to follow this tutorial.

## Getting Started with Claude Desktop

### Downloading Claude Desktop

[Claude Desktop](https://claude.com/download) is a desktop application developed by Anthropic that allows us to interact with Claude directly from our local machine.

Let us start by navigating to the official [Claude download page](https://claude.com/download).

![Claude Desktop Download Page](/assets/images/claude-desktop-download.png)

Click on the **Download for Windows** button to download the Claude Desktop installer. Alternatively, Claude Desktop can also be installed through the Microsoft Store.

### Installing Claude Desktop

Once the download is complete, execute the downloaded installer to begin the installation of Claude Desktop.

Follow the on-screen instructions to complete the installation.

For more information regarding the installation of Claude Desktop on various operating systems, please refer to the official [Claude Desktop installation documentation](https://support.claude.com/en/articles/10065433-install-claude-desktop).

### Setting up Claude Desktop

Launch Claude Desktop once the installation is complete.

![Claude Desktop Welcome Screen](/assets/images/claude-desktop-welcome.png)

To get started with Claude, we need to sign in using a Claude account. If you do not already have an account, proceed with creating one.

Once we have successfully signed in, we should be presented with the Claude Desktop interface, as seen below.

![Claude Desktop Interface](/assets/images/claude-desktop-home.png)

Before we proceed with configuring our MCP connector, let us perform a simple test to ensure that we are able to interact with Claude.

Submit the following prompt:

> What is Cyber Threat Intelligence (CTI), and how is it leveraged in a Security Operations Center (SOC)?

![Claude Desktop Sample Prompt and Response](/assets/images/claude-desktop-sample-prompt.png)

Great! We now have a working installation of Claude Desktop.

## Integrating NetAPI MCP with Claude

### Configuring the NetAPI MCP Connector

According to the [official Claude documentation](https://support.claude.com/en/articles/11175166-get-started-with-custom-connectors-using-remote-mcp), Claude allows us to connect to remote MCP servers by configuring custom connectors.

Let us navigate to **Plugins** within Claude Desktop.

![Claude Desktop Plugins](/assets/images/claude-desktop-plugins.png)

Click on the Add button and select the option to add a custom connector.

![Claude Desktop Add Custom Connector Option](/assets/images/claude-desktop-add-custom-connector-option.png)

![Claude Desktop Add Custom Connector Form](/assets/images/claude-desktop-add-custom-connector-form.png)

We will initially be prompted to specify the URL of the remote MCP server. As discussed earlier, we will be leveraging the public MCP endpoint provided by NetAPI.

We will leverage the following configuration parameters for our connector:

| Parameter             | Value                               |
|-----------------------|-------------------------------------|
| Connector Name        | NetAPI                              |
| Remote MCP Server URL | `https://mcp.netapi.com/mcp/public` |
| Authentication        | No sign-in                          |

Populate the **Server URL** field with the public NetAPI MCP endpoint and click on **Continue**.

![NetAPI MCP Connector Configuration](/assets/images/claude-netapi-mcp-configuration-1.png)

Claude will then attempt to detect the authentication mechanism supported by the MCP server and populate the connector details.

As seen in the screenshot below, Claude has automatically detected that our MCP server does not require authentication. Ensure that the connector name is set to **NetAPI** and the sign-in method is set to **No sign-in**.

![NetAPI MCP Connector Configuration](/assets/images/claude-netapi-mcp-configuration-2.png)

Since we are leveraging the public MCP endpoint provided by NetAPI, we do not need to configure any OAuth credentials, API keys, or additional request headers.

Review the configuration and click on **Add**. Claude will attempt to establish a connection with the remote NetAPI MCP server.

![NetAPI MCP Connector Connected](/assets/images/claude-netapi-mcp-connected.png)

Great! As seen in the above screenshot, we have successfully established a connection with the NetAPI MCP server.

The connector overview also provides some interesting information regarding our integration:

- The URL of the remote MCP server.
- The nine tools exposed by the MCP server, all of which are identified as read-only tools by Claude.
- The authorization requirement, which is displayed as **No sign-in required**.
- The external service to which Claude can send data (`mcp.netapi.com`).

### Validating the MCP Connection

Now that we have configured our MCP connector, let us perform a simple test to validate the integration.

Start a new conversation in Claude Desktop.

Click on the **(+)** button within the chat interface and navigate to **Plugins > Connectors**. Ensure that the toggle corresponding to the NetAPI connector is enabled for the conversation.

![Enabling the NetAPI Connector in Claude](/assets/images/claude-netapi-mcp-enabled.png)

Let us submit the following prompt:

> Using the NetAPI MCP server, check whether the domain example.com is listed in NetAPI's compromised domain feed. Do not use web search or other data sources.

Based on our understanding of the tools exposed by the NetAPI MCP server, we would expect Claude to leverage the `check_compromised` tool to accomplish this task.

Depending on the configured tool permissions, Claude may request our approval before invoking the tool.

![Claude NetAPI MCP Tool Approval](/assets/images/claude-netapi-mcp-tool-approval.png)

As seen in the above screenshot, Claude presents us with three options:

- **Deny:** Prevent the tool invocation.
- **Always allow:** Permit Claude to invoke this tool without requesting approval each time, subject to the configured permissions.
- **Allow once:** Permit this particular tool invocation.

For our initial test, click on **Allow once** after reviewing the operation that Claude intends to perform.

> Note: It is recommended to review the tool being invoked and the data being supplied to it before approving an operation. This is particularly important when working with MCP servers that expose tools capable of modifying data or performing actions on external systems.

Let us expand the activity details within the conversation to understand some of the operations performed by Claude.

![NetAPI MCP Tool Discovery](/assets/images/claude-netapi-mcp-tool-execution.png)

As seen in the above screenshot, Claude has searched for and loaded the definitions of five relevant tools exposed by the NetAPI MCP server, including `check_compromised`.

The tool definitions provide information regarding the available operations and the parameters required to invoke them.

Claude subsequently invokes the appropriate tool to check whether `example.com` is listed in the compromised domain feed.

Using the information returned by the MCP server, Claude generates the following response in natural language.

![Claude NetAPI MCP Validation Response](/assets/images/claude-netapi-mcp-validation-response.png)

According to the response generated by Claude, `example.com` was neither currently listed nor previously recorded in the NetAPI compromised domain feed.

Interestingly, Claude also highlights that the absence of a domain from a compromised domain feed does not necessarily imply that the domain is safe.

### Exploring the Available MCP Tools

One of the interesting features of MCP is that AI applications can discover the tools exposed by an MCP server. This allows them to identify the available operations and understand the parameters required to invoke them.

Let us navigate back to **Plugins** and select the NetAPI connector. Click on the Permissions tab.

Review the available tools and their associated permissions.

![NetAPI MCP Available Tools](/assets/images/claude-netapi-mcp-available-tools.png)

As seen in the above screenshot, all nine tools exposed by the public NetAPI MCP endpoint are available to us.

Claude also allows us to configure the permissions associated with individual tools. In our example, the tools are classified as read-only and their permissions are set to require user approval.

This is particularly useful when working with MCP servers that expose a combination of information retrieval and state-modifying operations, as we may want to enforce different approval requirements for different tools.

In addition to exploring the tools through the Claude Desktop interface, we can also interact with Claude in natural language to understand the capabilities made available through the integration.

Let us start a new conversation with the following prompt:

> List the MCP tools currently available to you through the NetAPI connector. For each tool, provide its exact name, a brief description, the supported input parameters, and an example of how it could be leveraged in Cyber Threat Intelligence. Do not invoke any of the tools or use web search.

![Exploring NetAPI MCP Tools Using Claude](/assets/images/claude-netapi-mcp-tool-discovery.png)

We can compare the information provided by Claude with the list of supported tools available in the [official NetAPI MCP documentation](https://netapi.com/help/mcp/).

The connector's actual tool definitions and official documentation should be treated as the authoritative references, rather than relying solely on the descriptions generated by the LLM.

What is particularly interesting here is that we do not necessarily need to remember the names of these tools or their input parameters when interacting with Claude. We can describe our objective in natural language, and Claude can identify and invoke the appropriate tools based on their definitions and our requirements.

## Practical Cyber Threat Intelligence Use Cases

Now that we have successfully integrated Claude with the NetAPI MCP server and explored the available tools, let us put this integration into practice.

For this section of the tutorial, we will explore several scenarios that a SOC analyst or a Cyber Threat Intelligence (CTI) analyst may encounter during their day-to-day activities.

We will start with relatively simple queries involving individual MCP tools and gradually move towards more complex investigations involving multiple MCP tools and the correlation of information retrieved from different datasets.

> Note: The following exercises were performed on 15 December 2026 using the free Claude plan and the public NetAPI MCP endpoint. We will explicitly instruct Claude not to leverage web search or other external data sources.
>
> Since we are interacting with regularly updated threat intelligence datasets, your results may differ from those captured in the screenshots.
>
> Some of the indicators presented in these exercises are associated with potentially malicious activity. Do not visit the domains or directly interact with the associated infrastructure.

I will perform the following six exercises within the same conversation that we used to explore the available NetAPI MCP tools.

### Use Case #1: Domain Reputation Analysis

#### Objective

One of the most common activities performed by a SOC analyst during a security incident investigation is to determine whether a domain is associated with any known malicious activity.

For instance, while investigating a phishing email or analyzing proxy logs, an analyst may come across an unfamiliar domain that requires further investigation.

To accomplish this, we can leverage the `check_compromised` tool exposed by the NetAPI MCP server. This tool allows us to check a domain against NetAPI's [compromised domain feed](https://netapi.com/compromised-urls/).

#### Prompt

For this exercise, I have selected a domain from the compromised domain feed published by NetAPI.

Let us submit the following prompt to Claude:

> Using NetAPI, investigate whether voyagesim.com is listed in the compromised domain feed.
>
> Determine whether the domain is currently listed or was listed in the past. Provide the threat classification, first seen date, last seen date, and any supporting information available.
>
> Explain your findings from a Cyber Threat Intelligence perspective. Do not use web search or other external data sources.

#### MCP Tool Execution

Based on our understanding of the NetAPI MCP server, we would expect Claude to leverage the `check_compromised` tool to perform this investigation.

Let us expand the tool execution details to understand the information exchanged between Claude and the MCP server.

![Domain Reputation Analysis - MCP Tool Execution](/assets/images/netapi-mcp-domain-reputation-tool-execution.png)

![Domain Reputation Analysis - MCP Tool Execution](/assets/images/netapi-mcp-domain-reputation-tool-execution-full-view.png)

Interestingly, Claude has leveraged three different tools exposed by the NetAPI MCP server to perform this investigation:

| MCP Tool            | Purpose                                                                       |
|---------------------|-------------------------------------------------------------------------------|
| `check_compromised` | Check whether the domain is listed in the compromised domain feed.            |
| `domain_rank`       | Determine whether the domain is included in the NetAPI Top 1 Million domains. |
| `registrar_info`    | Retrieve additional information regarding the domain registrar (ID: 839).     |

If we examine the request supplied to the `check_compromised` tool, we can see that Claude has extracted the domain name from our prompt and supplied it as the `value` parameter.

What I find particularly interesting here is that we did not explicitly instruct Claude to invoke the additional tools. Claude identified these tools as potentially useful in the context of our investigation.

#### Response and Analysis

Let us take a look at the response generated by Claude.

![Domain Reputation Analysis - Claude Response](/assets/images/netapi-mcp-domain-reputation-response.png)

Some of the interesting findings from our investigation are summarized below:

| Attribute                           | Finding                        |
|-------------------------------------|--------------------------------|
| Domain                              | `voyagesim[.]com`              |
| Listed at the Time of Investigation | Yes                            |
| Matched Value                       | Exact domain match             |
| Threat Type                         | `cert-polska`                  |
| Block Reason                        | `hole.cert.pl`                 |
| First Seen                          | 18 July 2026                   |
| Last Seen                           | 15 December 2026, 01:07:48 UTC |
| Registrar                           | Realtime Register B.V.         |
| Registrar ID                        | 839                            |
| NetAPI Top 1M                       | Not listed                     |

If we compare the response generated by Claude with the information returned by the `check_compromised` tool, we can see that Claude has accurately extracted and presented several of the relevant fields.

Another interesting observation is Claude's interpretation of the `threat_type` field. In this particular example, the value `cert-polska` identifies how the domain was included in the compromised feed, rather than identifying a specific malware family, threat actor, or attack technique.

The first and last seen dates span approximately five months. However, this does not necessarily imply that the domain was continuously listed or that malicious content was hosted on the domain throughout this period.

Furthermore, the additional registrar and domain popularity information provides context that could be useful during a threat intelligence investigation. However, neither the registrar nor the popularity ranking of a domain can independently establish whether it is malicious.

> Note: The presence of a domain in a threat intelligence feed should be interpreted in the context of its classification, supporting evidence, and associated timestamps. Similarly, the absence of a domain from a feed does not necessarily imply that it is safe.

*Data source: [NetAPI Compromised Domain Feed](https://netapi.com/compromised-urls/) ([CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)).*

### Use Case #2: IP Address Reputation Analysis

#### Objective

Similar to domains, IP addresses are frequently encountered during security incident investigations.

Consider a scenario where a SOC analyst identifies an external IP address associated with repeated authentication failures or suspicious inbound connections. One of the activities the analyst may perform is to check the reputation of the IP address.

NetAPI maintains a [compromised IP address feed](https://netapi.com/compromised-ips/) that we can query using the same `check_compromised` tool explored in the previous use case.

#### Prompt

For this exercise, I have selected an IPv4 address from NetAPI's compromised IP address feed.

Let us submit the following prompt:

> Using NetAPI, investigate the reputation of the IP address 1.15.231.179.
>
> Determine whether the IP address is currently listed or was recently listed in the compromised IP address feed. Include any available timestamps, reasons for listing, and supporting information.
>
> Summarize your findings and explain how this information could be leveraged by a SOC analyst. Do not use web search or other external data sources.

#### MCP Tool Execution

![IP Address Reputation Analysis - MCP Tool Execution](/assets/images/netapi-mcp-ip-reputation-tool-execution.png)

![IP Address Reputation Analysis - MCP Tool Execution](/assets/images/netapi-mcp-ip-reputation-tool-execution-full-view.png)


As seen in the above screenshots, Claude has leveraged the same MCP tool (`check_compromised`) that we explored in our previous use case.

However, instead of supplying a domain name as the input parameter, Claude has supplied an IPv4 address.

Some of the interesting fields returned by the MCP server in this example include:

| Field          | Value                               |
|----------------|-------------------------------------|
| `type`         | `ip`                                |
| `listed_now`   | `true`                              |
| `listed_ever`  | `true`                              |
| `first_seen`   | `2026-12-02`                        |
| `last_seen`    | `2026-12-15 05:09:27 UTC`           |
| `block_reason` | NetAPI network sensors: brute force |
| `threat_type`  | `null`                              |
| `registrar`    | `null`                              |

Notice that although the same tool has been leveraged for both domain and IP address reputation checks, some of the fields returned are specific to the type of indicator being investigated.

For instance, the `registrar` and `threat_type` fields contain null values in this particular response. Claude needs to account for these differences when interpreting the information returned by the MCP server.

#### Response and Analysis

![IP Address Reputation Analysis - Claude Response](/assets/images/netapi-mcp-ip-reputation-response.png)

According to the intelligence retrieved from NetAPI, the IP address `1.15.231[.]179` was listed in the compromised IP address feed at the time of performing our investigation due to brute-force activity detected by NetAPI's network sensors.

What I find particularly interesting about this response is that Claude has not simply presented the information retrieved from NetAPI. It has also attempted to interpret the intelligence and provide recommendations from a SOC analyst's perspective.

For instance, Claude recommends searching firewall, VPN, SSH, RDP, and identity provider logs for activity associated with the IP address. It also highlights the importance of identifying successful authentication attempts following repeated authentication failures.

Claude also acknowledges that the information returned by NetAPI does not provide details regarding the targeted ports or protocols, the volume of authentication attempts, or the identity of the threat actor.

The first and last seen dates span approximately two weeks. However, this does not establish that brute-force activity was continuously observed throughout this period.

It is also worth noting that the assessment of this indicator as potentially high priority in the context of authentication services is Claude's interpretation, rather than a severity classification assigned by NetAPI.

While IP address reputation can provide valuable context during an investigation, it is important to consider factors such as shared hosting infrastructure, dynamic IP address allocation, and the age of the intelligence.

It is therefore recommended to correlate the information obtained from threat intelligence feeds with other sources of evidence, such as firewall logs, SIEM events, and network traffic.

*Data source: [NetAPI Compromised IP Address Feed](https://netapi.com/compromised-ips/) ([CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)).*

### Use Case #3: Newly Registered Domain Analysis

#### Objective

One of the interesting capabilities provided by NetAPI is the ability to search for newly registered domains containing a specified keyword.

Newly registered domain (NRD) intelligence can be leveraged for a variety of activities, including brand monitoring, threat hunting, and identifying domains that may warrant further investigation.

Unlike our previous two use cases, where we supplied a specific indicator for investigation, our objective here is to discover indicators based on a search criterion.

To accomplish this, we can leverage the `search_new_domains` tool exposed by the NetAPI MCP server.

#### Prompt

For this example, I have chosen the keyword "security".

Let us attempt to identify recently registered domains containing this keyword.

> Using NetAPI, search for domains containing the keyword "security" that were registered within the last 7 days.
>
> Limit the results to 25 domains.
>
> Present the domain names, Top-Level Domains (TLDs), and dates on which they were added to the dataset in a tabular format.
>
> Identify any interesting naming patterns and summarize your observations. Indicate whether the returned results represent the complete set of matches or a limited subset.
>
> Do not use web search or other external data sources.

#### MCP Tool Execution

![Newly Registered Domain Analysis - MCP Tool Execution](/assets/images/netapi-mcp-new-domains-tool-execution.png)

![Newly Registered Domain Analysis - MCP Tool Execution](/assets/images/netapi-mcp-new-domains-tool-execution-full-view.png)


Let us examine the input parameters that Claude has supplied to the `search_new_domains` tool.

{% highlight json %}
{
    "query": "security",
    "days": 7,
    "limit": 25
}
{% endhighlight %}

We can see how Claude has translated the requirements specified in our natural language prompt into the corresponding input parameters supported by the MCP tool.

The MCP server has also indicated that the search uses a `contains` matching mechanism and covers domains added to the dataset since 9 December 2026.

Since we have not specified a particular TLD in our prompt, the `tld` field in the response is set to `null`, indicating that the search is not restricted to a specific TLD.

#### Response and Analysis

![Newly Registered Domain Analysis - Claude Response](/assets/images/netapi-mcp-new-domains-response.png)

As requested in our prompt, Claude has presented 25 domains containing the keyword `security` in a tabular format, along with their respective TLDs and dates of addition to the dataset.

One of the interesting observations is that the results returned by NetAPI have been identified as truncated. This means that the 25 domains presented in the response constitute only a subset of the available matches.

If we examine the domain names presented in the screenshot, we can also observe several different naming patterns, including references to account security, AI-related security services, and more generic security-related terminology.

Another important distinction is that the dates presented in the response represent when the domains were added to NetAPI's dataset. These dates should not necessarily be interpreted as independently verified domain registration timestamps.

What is particularly interesting about this use case is that we are no longer limited to investigating indicators that we already know about. We can leverage the capabilities exposed by the MCP server to discover domains based on criteria specified in natural language.

However, it is important to note that the age of a domain or the presence of a particular keyword within its name is not sufficient to determine whether it is malicious.

### Use Case #4: Top-Level Domain (TLD) Analysis

#### Objective

A Top-Level Domain (TLD) is the last component of a domain name. For instance, `.com`, `.org`, `.net`, and `.xyz` are examples of TLDs.

From a Cyber Threat Intelligence perspective, analyzing statistics associated with different TLDs can provide interesting insights into domain registration trends and the prevalence of domains associated with malicious activity.

NetAPI publishes a [Top Abused TLDs Report](https://netapi.com/research/tld-abuse/) and makes TLD-related statistics available through its MCP server.

For this exercise, let us perform a comparative analysis of three TLDs:

- `.com`
- `.xyz`
- `.top`

#### Prompt

> Using NetAPI, perform a comparative analysis of the .com, .xyz, and .top Top-Level Domains (TLDs).
>
> For each TLD, retrieve the following information, where available:
>
> - Number of active domains.
> - Number of newly registered domains in the last 24 hours.
> - Number of compromised domains.
> - Reported abuse rate.
> - Date associated with the statistics.
>
> Present the results in a comparative table and explain the difference between the absolute number of compromised domains and the abuse rate.
>
> Do not use web search or other external data sources.

#### MCP Tool Execution

For this use case, Claude has leveraged the `tld_stats` tool three times, once for each of the TLDs specified in our prompt.

![TLD Analysis - MCP Tool Execution](/assets/images/netapi-mcp-tld-analysis-tool-execution.png)

![TLD Analysis - MCP Tool Execution](/assets/images/netapi-mcp-tld-analysis-tool-execution-full-view.png)

If we examine the individual tool invocations, we can see that Claude has supplied a different value for the `tld` parameter during each invocation.

For instance, the request associated with the `.com` TLD is as follows:

{% highlight json %}
{
    "tld": "com"
}
{% endhighlight %}

Similar requests are made for the `xyz` and `top` TLDs.

Claude subsequently consolidates the information returned by the three tool invocations into a single comparative analysis.

#### Response and Analysis

![TLD Analysis - Claude Response](/assets/images/netapi-mcp-tld-analysis-response.png)

The following table summarizes some of the key findings from our investigation:

| Metric | `.com` | `.xyz` | `.top` |
| --- | ---: | ---: | ---: |
| Active Domains                                 | 172,806,254 | 11,973,177 | 6,356,192 |
| New Domains (24 Hours)                         | 140,633     | 73,888     | 35,985    |
| Compromised Domains                            | 29,093      | 1,376      | 3,624     |
| Reported Abuse Rate                            | 0.0168%     | 0.0115%    | 0.057%    |
| Compromised Domains per 100,000 Active Domains | 16.8        | 11.5       | 57.0      |

The domain statistics correspond to 14 December 2026, while the compromised domain statistics correspond to 15 December 2026.

As seen in the above table, the `.com` TLD accounts for the largest number of compromised domains among the three TLDs investigated.

However, when we consider the proportion of compromised domains relative to the total number of active domains, we can see that the `.top` TLD has the highest reported abuse rate.

In fact, the reported abuse rate of `.top` is approximately 3.4 times that of `.com`, despite having a considerably smaller number of compromised domains.

Claude has also normalized the figures by calculating the number of compromised domains per 100,000 active domains, allowing us to compare the three TLDs irrespective of their size.

What I find particularly interesting about this exercise is that Claude has not only retrieved information from NetAPI through multiple MCP tool invocations but has also performed additional calculations and interpreted the results to address our objective.

> Note: The abuse rates reported by NetAPI are based on its own datasets and detection methodology. They should not be interpreted as a comprehensive measurement of all malicious activity associated with a TLD. Furthermore, the TLD of a domain should not be used in isolation to determine whether the domain is malicious.

*Data source: [NetAPI TLD Abuse Report](https://netapi.com/research/tld-abuse/).*

### Use Case #5: Brand Monitoring and Potential Phishing Domain Identification

#### Objective

Brand impersonation is a common technique leveraged in phishing campaigns. Threat actors may register domains containing the names of well-known organizations in an attempt to deceive unsuspecting users.

Let us build upon the concepts explored in Use Case #3 by combining newly registered domain intelligence with domain reputation information.

For this exercise, I have chosen Microsoft as an example of a widely recognized brand.

Our objective is to identify recently registered domains containing the keyword "microsoft", examine their naming patterns, and check a subset of the results against NetAPI's compromised domain feed.

#### Prompt

> Using NetAPI, perform a brand monitoring investigation for Microsoft.
>
> Identify up to 15 domains containing the keyword "microsoft" that were registered within the last 7 days.
>
> From the returned results, select up to 5 domains that warrant further review based on their naming patterns and explain why you selected them.
>
> Check each of the selected domains against NetAPI's compromised domain feed.
>
> Present your findings in a table containing the domain name, date added to the dataset, observed naming pattern, compromised feed status, and recommended next steps for investigation.
>
> Clearly distinguish between domains listed in the compromised feed and domains that merely exhibit potentially suspicious naming patterns.
>
> Do not visit the identified domains, use web search, or leverage other external data sources.

#### MCP Tool Execution

Unlike some of our previous exercises, accomplishing this objective requires Claude to leverage different MCP tools in a coordinated manner.

Claude initially invokes the `search_new_domains` tool to retrieve a list of recently registered domains containing the keyword `microsoft`. It then examines the returned domain names and selects five domains for further investigation using the `check_compromised` tool.

![Brand Impersonation Investigation - MCP Tool Execution](/assets/images/netapi-mcp-brand-monitoring-tool-execution-tool-1.png)

![Brand Impersonation Investigation - MCP Tool Execution](/assets/images/netapi-mcp-brand-monitoring-tool-execution-tool-2.png)

![Brand Impersonation Investigation - MCP Tool Execution](/assets/images/netapi-mcp-brand-monitoring-tool-execution-full-view.png)

If we examine the activity details in the above screenshot, we can see that Claude has performed a total of six NetAPI MCP tool invocations:

| MCP Tool | Number of Invocations | Purpose |
| --- | ---: | --- |
| `search_new_domains` | 1                     | Retrieve domains containing the keyword `microsoft`.               |
| `check_compromised`  | 5                     | Perform individual reputation checks on the five selected domains. |

In this particular scenario, the domain names retrieved through the `search_new_domains` tool are analyzed by Claude, which then determines which values should be supplied to subsequent invocations of the `check_compromised` tool.

#### Response and Analysis

![Brand Impersonation Investigation - Claude Response](/assets/images/netapi-mcp-brand-monitoring-response.png)

The initial search returned 15 domains containing the keyword `microsoft`, of which Claude selected five for further investigation based on their naming patterns.

According to Claude's response, none of the five selected domains were currently or historically listed in NetAPI's compromised domain feed at the time of our investigation.

This is an interesting result because it demonstrates the distinction between a potentially suspicious naming pattern and an indicator that is supported by existing threat intelligence.

Although some of the domain names include terminology associated with accounts, authentication, and email services, we do not have sufficient evidence from this investigation to establish that they are being leveraged for phishing.

It is also important to critically evaluate some of the recommendations generated by Claude. For instance, the presence of MX records associated with a domain does not independently establish that the domain is being used for email spoofing. Similarly, any recommendation to proactively block a domain would need to be evaluated against additional intelligence, business requirements, and the organization's security policies.

The search results were also truncated, meaning that our investigation does not represent an exhaustive assessment of all recently observed domains containing the Microsoft brand name.

Instead of manually performing a search for newly registered domains, selecting indicators for further investigation, individually checking their reputation, and consolidating the findings, we can describe the overall objective in natural language.

Claude can then leverage the appropriate MCP tools to perform the individual operations and consolidate the information retrieved from NetAPI.

### Use Case #6: Multi-Tool Threat Intelligence Investigation

#### Objective

For our final use case, let us attempt to perform a more comprehensive threat intelligence investigation by leveraging several capabilities exposed by the NetAPI MCP server.

Consider a scenario where a SOC analyst needs to prepare a preliminary intelligence assessment of a suspicious domain identified during a security incident investigation.

Apart from checking whether the domain is listed in a compromised domain feed, it may be valuable to gather additional context associated with the domain, its TLD, and its domain registrar, where such information is available.

Our objective is to retrieve and consolidate this information into a structured threat intelligence summary.

#### Prompt

For this exercise, I have selected a domain from the compromised domain feed published by NetAPI, similar to what was done in Use Case #1.

> Act as a Cyber Threat Intelligence analyst and perform a preliminary investigation of the domain cv-server.com using the available NetAPI tools.
>
> Your investigation should cover the following:
>
> 1. Determine whether the domain is currently or was previously listed in the compromised domain feed, including any available threat classification and supporting information.
> 2. Determine whether the domain is ranked within NetAPI's Top 1 Million domains.
> 3. Retrieve relevant registration and abuse statistics associated with the domain's TLD.
> 4. If the domain registrar is identified in the returned information, retrieve relevant statistics associated with the registrar.
> 5. Consolidate the findings into a structured Cyber Threat Intelligence assessment.
>
> The assessment should include an executive summary, observed intelligence, interpretation, limitations, and recommended next steps for further investigation.
>
> Clearly distinguish factual information returned by NetAPI from your own interpretations. Do not make assumptions about unavailable information.
>
> Do not visit the domain, use web search, or leverage other external data sources.

#### MCP Tool Execution

Based on the requirements specified in our prompt, we would expect Claude to potentially leverage four tools exposed by the NetAPI MCP server:

- `check_compromised`
- `domain_rank`
- `tld_stats`
- `registrar_info`

However, as we will see in the following screenshots, Claude has taken a slightly different approach to performing this investigation.

![Multi-Tool Threat Intelligence Investigation - MCP Tool Execution](/assets/images/netapi-mcp-multi-tool-execution-tool-1.png)

![Multi-Tool Threat Intelligence Investigation - MCP Tool Execution](/assets/images/netapi-mcp-multi-tool-execution-tool-2.png)

![Multi-Tool Threat Intelligence Investigation - MCP Tool Execution](/assets/images/netapi-mcp-multi-tool-execution-tool-3.png)

![Multi-Tool Threat Intelligence Investigation - MCP Tool Execution](/assets/images/netapi-mcp-multi-tool-execution-full-view.png)

Interestingly, Claude has invoked only three of the four MCP tools that we initially anticipated.

| MCP Tool            | Invoked During This Investigation? | Purpose                                                                        |
|---------------------|------------------------------------|--------------------------------------------------------------------------------|
| `check_compromised` | Yes                                | Retrieve the reputation and classification of the domain.                      |
| `domain_rank`       | Yes                                | Retrieve information regarding the popularity ranking of the domain.           |
| `registrar_info`    | Yes                                | Retrieve information associated with registrar ID 2482.                        |
| `tld_stats`         | No                                 | Claude has reused the `.com` statistics retrieved earlier in the conversation. |

Since we performed this investigation in the same conversation as some of our earlier use cases, Claude already had access to the `.com` statistics retrieved during Use Case #4.

Rather than invoking the `tld_stats` tool again, Claude has leveraged the information already available within the conversation context.

This is another interesting aspect of working with LLMs and MCP. Depending on the information available within the conversation, the LLM may determine that an additional tool invocation is not necessary to accomplish the requested objective.

#### Response and Analysis

![Multi-Tool Threat Intelligence Investigation - Claude Response](/assets/images/netapi-mcp-multi-tool-response.png)

Some of the key findings from the preliminary Cyber Threat Intelligence assessment generated by Claude are summarized below:

| Attribute                           | Finding                                       |
|-------------------------------------|-----------------------------------------------|
| Domain                              | `cv-server[.]com`                             |
| Listed at the Time of Investigation | Yes                                           |
| Threat Type                         | `sinkhole-ns`                                 |
| Block Reason                        | NetAPI: sinkholed malware domain              |
| First Seen                          | 21 November 2026                              |
| Last Seen                           | 14 December 2026, 16:01:56 UTC                |
| NetAPI Top 1M                       | Not listed                                    |
| Registrar                           | Stichting Registrar of Last Resort Foundation |
| Registrar ID                        | 2482                                          |
| Registrar Abuse Statistics          | Not available                                 |

An important aspect of this investigation is the classification of the domain as a sinkholed malware domain.

In the context of Cyber Security, sinkholing involves redirecting traffic associated with malicious infrastructure towards controlled infrastructure, often for the purpose of disrupting malicious communications or identifying compromised systems.

Hence, although the domain is listed in the compromised domain feed, this does not necessarily imply that it is currently being controlled by a threat actor.

From a SOC analyst's perspective, identifying internal systems attempting to communicate with such a domain could be particularly valuable during an investigation.

Another interesting observation is that NetAPI did not return abuse statistics for the associated registrar. The absence of this information should not be interpreted as an abuse rate of zero.

Claude has also incorporated the `.com` TLD statistics retrieved during our earlier investigation and has explicitly acknowledged the reuse of this information in its response.

While reusing previously retrieved information may reduce unnecessary tool invocations, it also introduces an important consideration regarding the freshness of the underlying intelligence.

In scenarios where the latest available intelligence is critical, it may be necessary to explicitly instruct the LLM to perform fresh lookups rather than relying on information retrieved earlier in the conversation.

It is equally important to understand the limitations of this investigation. For instance, the popularity ranking of a domain, the abuse rate of its TLD, or statistics associated with its registrar may provide additional context, but none of these factors independently establish whether a particular domain is malicious.

Furthermore, since we are leveraging the public NetAPI MCP endpoint, certain capabilities, such as detailed domain registration and hosting infrastructure lookups, are not available to us.

The results of this investigation should therefore be treated as preliminary intelligence that can assist an analyst in performing further investigations, rather than as a definitive security verdict.

Through the six use cases explored in this section, we have gradually progressed from performing individual indicator reputation checks to conducting investigations involving multiple MCP tools and the correlation of information from different datasets.

## Understanding MCP Tool Execution

Throughout the previous sections of this tutorial, we have leveraged several tools exposed by the NetAPI MCP server without explicitly writing any code to interact with the underlying APIs.

But what exactly happens behind the scenes when we submit a prompt to Claude that requires the execution of an MCP tool?

Let us revisit our IP Address Reputation Analysis use case to understand this better.

### Tool Discovery

According to the official [MCP Architecture documentation](https://modelcontextprotocol.io/docs/2026-07-28/learn/architecture), MCP leverages JSON-RPC 2.0 as the foundation for communication between MCP clients and servers.

One of the interesting capabilities of MCP is the ability of clients to discover the tools exposed by an MCP server. This is accomplished through the `tools/list` method.

For each tool, the MCP server provides information such as:

- **Name:** The identifier of the tool.
- **Description:** Information regarding the purpose and functionality of the tool.
- **Input Schema:** A definition of the parameters accepted by the tool, including their data types and any applicable constraints.

This information allows the AI application to make the available tools and their definitions accessible to the LLM.

For instance, in the context of our implementation, Claude can discover that the NetAPI MCP server exposes a tool called `check_compromised`, which can be leveraged to check domains and IP addresses against NetAPI's compromised indicator feeds.

We observed an example of this behaviour while validating our MCP connection earlier in this tutorial, where Claude searched for and loaded the definitions of five relevant NetAPI tools.

When we subsequently asked Claude to explore the capabilities of the NetAPI MCP server, it loaded the definitions of all nine tools available through the public endpoint.

It is important to distinguish between discovering the definition of an MCP tool and actually invoking the tool to perform an operation.

### Tool Selection

When we submit a prompt to Claude requesting an IP address reputation check, the LLM interprets our requirements and identifies an appropriate tool based on the capabilities available to it.

In this particular scenario, the appropriate tool is `check_compromised`.

What is interesting here is that we do not necessarily need to know the name of the tool, the underlying REST API endpoint, or the parameters required to make the request. We simply describe our objective in natural language.

The LLM can leverage the tool definition to determine which operation needs to be performed and construct the appropriate input.

As we observed in Use Case #1, Claude may also identify additional tools that could provide valuable context for an investigation, even when we have not explicitly requested their execution.

The selection of tools can therefore depend on several factors, including our prompt, the available tool definitions, and the information already available within the conversation.

### Tool Invocation

Once the appropriate tool and its input parameters have been identified, the MCP client can invoke the tool using the `tools/call` method, subject to the permissions configured within the AI application.

Let us consider what a simplified MCP request for our IP address reputation check might look like.

{% highlight json %}
{
    "jsonrpc": "2.0",
    "id": 1,
    "method": "tools/call",
    "params": {
        "name": "check_compromised",
        "arguments": {
            "value": "1.15.231.179"
        }
    }
}
{% endhighlight %}

Let us understand some of the important elements in the above request:

- `jsonrpc` - The version of the JSON-RPC protocol.
- `id` - An identifier used to correlate the request with its corresponding response.
- `method` - The MCP operation to be performed. In our case, `tools/call` indicates that we want to invoke a tool.
- `name` - The name of the MCP tool to be invoked.
- `arguments` - The input parameters supplied to the tool.

> Note: The above JSON request is an illustrative and simplified representation of an MCP tool invocation, rather than an actual network capture from Claude. The tool name and input argument are based on our implementation, while protocol-specific metadata and transport headers have been omitted for simplicity.
>
> For more information regarding the structure of MCP tool requests, please refer to the [official MCP Tools specification](https://modelcontextprotocol.io/specification/2026-07-28/server/tools).

### Interaction with the Underlying REST API

As mentioned earlier in this tutorial, MCP does not necessarily replace REST APIs.

The NetAPI MCP server provides an excellent practical example of this.

According to the [NetAPI MCP GitHub repository](https://github.com/coderockers/netapi-mcp), the MCP server leverages the underlying NetAPI JSON API to retrieve the information requested through its tools.

For instance, according to the [NetAPI API documentation](https://netapi.com/help/api/), an equivalent REST API request for our IP address reputation check would be:

{% highlight bash %}
curl.exe -G "https://netapi.com/api-json/" --data-urlencode "method=compromised-check" --data-urlencode "value=1.15.231.179"
{% endhighlight %}

Readers who are familiar with REST APIs could also experiment with the above request and compare the information returned directly by NetAPI with the information presented in the MCP tool execution details.

Since we are interacting with a live threat intelligence source, the results may differ depending on when the request is executed.

Hence, the MCP server acts as an intermediary that exposes the functionality of the underlying API through a standardized interface that MCP-compatible AI applications can leverage.

Interestingly, we did not have to manually construct or execute this REST API request during our investigation. The MCP server handled the interaction with the underlying API.

### Tool Response and Interpretation

Once the requested operation has been performed, the MCP server returns the result to the MCP client.

In the context of our IP address reputation investigation, some of the relevant fields returned by the underlying NetAPI API include:

| Field           | Description                                                                                                                         |
|-----------------|-------------------------------------------------------------------------------------------------------------------------------------|
| `value`         | The indicator supplied for investigation.                                                                                           |
| `type`          | The type of indicator, such as a domain or an IP address.                                                                           |
| `listed_now`    | Indicates whether the indicator meets the current listing criteria.                                                                 |
| `listed_ever`   | Indicates whether the indicator has been listed within the applicable historical period, including its current listing.             |
| `first_seen`    | The date on which the indicator was first observed, where available.                                                                |
| `last_seen`     | The most recent observation of the indicator, where available.                                                                      |
| `block_reason`  | The reason associated with the listing.                                                                                             |
| `threat_type`   | The threat classification, where applicable.                                                                                        |
| `source`        | Information regarding the underlying intelligence source.                                                                           |
| `matched_value` | The indicator that matched an entry in the compromised feed. For domain-related queries, this may also be a matching parent domain. |
| `registrar`     | Information regarding the associated domain registrar, where available.                                                             |
| `note`          | Additional contextual information regarding the listing or lookup result.                                                           |

> Note: According to the NetAPI API documentation, for IP addresses, `listed_now` refers to activity observed within the last 48 hours, while `listed_ever` covers the last 30 days.
>
> Since `listed_ever` also includes the current listing, a value of `true` does not necessarily indicate that there was a separate historical listing. The interpretation of these fields may also differ depending on the type of indicator being investigated.

Claude can then leverage the information returned by the MCP server as additional context when generating its response.

There is an important distinction to be made here:

- The information retrieved from NetAPI represents the data provided by the external intelligence source.
- The assessment, interpretation, and recommendations generated by Claude represent the output of the LLM based on the available information.

For instance, NetAPI may indicate that an IP address has been associated with brute-force activity. Claude may subsequently recommend searching firewall, VPN, and authentication logs for activity associated with the IP address.

While the former is intelligence retrieved from NetAPI, the latter is a recommendation generated by the LLM.

### Putting It All Together

The following diagram illustrates the sequence of activities involved in our example, from submitting a prompt to receiving a response from Claude.

![MCP Tool Execution Flow - Claude and NetAPI](/assets/images/claude-netapi-mcp-tool-execution-flow.png)

*Conceptual representation of MCP tool discovery, invocation, interaction with the underlying REST API, and response generation.*

As demonstrated in our previous use cases, we can take this a step further by specifying an objective that requires multiple tool invocations. The information returned by one tool can potentially be leveraged as input to another, allowing us to perform more comprehensive investigations.

However, it is important to remember that MCP provides a standardized mechanism for exchanging information and invoking tools. It does not guarantee the accuracy of the underlying data, the suitability of the tools selected by the LLM, or the correctness of its interpretation.

This is particularly important when leveraging these technologies in the Cyber Security domain, where the information generated may influence operational and security-related decisions.

## Security Considerations and Limitations

Throughout this tutorial, we have explored some of the interesting possibilities associated with leveraging LLMs and MCP in the context of Cyber Threat Intelligence.

While these technologies can assist security analysts in performing investigations and reduce the effort involved in manually querying and correlating information from different sources, there are several security considerations and limitations that we need to be aware of.

### Data Privacy and Confidentiality

As discussed in the Solution Architecture section of this tutorial, although we have installed Claude Desktop on our local machine, the processing of our prompts and the communication with the remote NetAPI MCP server involve externally hosted infrastructure.

Depending on the nature of our investigation, information supplied to the LLM or passed to an MCP server as part of a tool invocation could contain sensitive or confidential data.

Consider a scenario where a SOC analyst is investigating a security incident involving an organization's internal infrastructure. The information associated with the incident may include:

- Internal IP addresses, hostnames, and domain names.
- Usernames and email addresses.
- Security logs and incident details.
- Information regarding vulnerabilities and security controls.
- Indicators of Compromise (IoCs) associated with an ongoing investigation.

Depending on the organization's security policies and regulatory requirements, it may not be permissible to share such information with externally hosted AI applications or MCP servers.

Hence, before leveraging these technologies in an enterprise environment, it is important to understand the associated data flows, privacy policies, data retention practices, and organizational requirements.

> Note: For the purpose of this tutorial, we have deliberately leveraged publicly available threat intelligence data.

### Trust and Permissions

According to the [official Claude documentation](https://support.claude.com/en/articles/11175166-get-started-with-custom-connectors-using-remote-mcp), users should only connect Claude to remote MCP servers that they trust and carefully review the associated tool approval requests.

It is important to understand that MCP servers can expose tools that perform a wide variety of operations, not all of which are necessarily read-only.

Consider the following examples of operations that could potentially be exposed as MCP tools in the Cyber Security domain:

- Querying security events from a SIEM platform.
- Creating or closing incidents on a SOAR platform.
- Blocking an IP address on a firewall.
- Isolating an endpoint through an EDR platform.
- Disabling a user account in an identity management system.

While the first operation involves retrieving information, the remaining operations involve modifying the state of external systems and could potentially have a significant operational impact.

In our implementation, we have primarily leveraged tools that retrieve information from NetAPI's datasets. However, when integrating AI applications with enterprise security platforms, it is strongly recommended to:

- Evaluate the trustworthiness of the MCP server and its provider.
- Understand the functionality of the tools exposed by the MCP server.
- Adhere to the principle of least privilege when configuring access permissions.
- Review the input parameters supplied during tool invocations.
- Enforce human approval for sensitive or potentially disruptive operations.
- Maintain audit logs of tool invocations and their associated outcomes.

The fact that an LLM is capable of performing an operation does not necessarily mean that it should be permitted to perform it autonomously.

### Prompt Injection

Another interesting security challenge associated with LLMs is *Prompt Injection*.

In simple terms, prompt injection involves introducing instructions into the information processed by an LLM in an attempt to influence its behaviour beyond the intended objective.

In the context of MCP, an AI application may retrieve information from external systems through tool invocations. The information returned by these systems could potentially contain malicious instructions intended to manipulate the behaviour of the LLM.

Consider a scenario where an AI application retrieves and analyzes the contents of a suspicious email as part of a phishing investigation. The email itself could contain instructions intended to influence the LLM, such as convincing it to disregard the original investigation objective or disclose information retrieved from other connected systems.

This is commonly referred to as *Indirect Prompt Injection*.

The potential impact of such an attack becomes particularly significant when the AI application has access to multiple MCP servers or tools that are capable of performing sensitive operations.

Hence, information retrieved from external systems should be treated as potentially untrusted data. Appropriate security controls should be enforced at the application and tool levels, rather than relying solely on instructions supplied to the LLM.

For more information regarding security risks and best practices associated with MCP, I recommend referring to the [official MCP documentation](https://modelcontextprotocol.io/docs/2026-07-28/tutorials/security/security_best_practices).

### Accuracy of LLM Responses

One of the limitations associated with LLMs is their ability to generate information that may appear convincing but is factually incorrect. This phenomenon is commonly referred to as *Hallucination*.

While MCP enables an LLM to retrieve information from external data sources, it does not necessarily eliminate the possibility of hallucinations or incorrect interpretations.

For instance, in the context of the use cases explored in this tutorial, an LLM could potentially:

- Interpret an indicator that is not listed in a compromised feed as being safe.
- Classify a newly registered domain as malicious solely based on its name.
- Incorrectly interpret timestamps or statistical information returned by an MCP tool.
- Draw conclusions regarding a threat actor without sufficient supporting evidence.
- Generate recommendations that are not appropriate for the context of the investigation.

This is one of the reasons why, throughout our practical use cases, we have made an effort to examine the actual information exchanged during MCP tool invocations rather than simply relying on the final response generated by Claude.

It is important to distinguish between the information retrieved from the underlying data source and the conclusions drawn by the LLM.

### Quality and Coverage of Threat Intelligence

The effectiveness of our investigations also depends on the quality, coverage, and freshness of the underlying threat intelligence datasets.

No single threat intelligence source can be expected to provide complete visibility into all malicious activity on the Internet.

Furthermore, the reputation of an indicator can change over time. A domain that was previously associated with a phishing campaign may no longer be operational, while an IP address previously associated with malicious activity may have been reassigned to a legitimate entity.

Some important factors to consider when interpreting threat intelligence include:

- The source of the intelligence and its detection methodology.
- The frequency at which the underlying datasets are updated.
- The availability of supporting evidence and associated timestamps.
- The possibility of false positives and false negatives.
- The context in which the indicator was observed within the organization's environment.

While the intelligence provided by NetAPI can serve as a valuable source of context, it is recommended to correlate the findings with other threat intelligence sources and telemetry available within the SOC before arriving at a conclusion.

### Operational Limitations

For the purpose of this tutorial, we have leveraged the public NetAPI MCP endpoint along with the free Claude plan.

While this approach is sufficient for exploring the concepts and use cases discussed in this tutorial, both platforms impose certain usage limitations.

According to the [NetAPI MCP Server documentation](https://netapi.com/help/mcp/), the available tools, request limits, and maximum number of results may vary depending on the type of access and subscription.

Furthermore, certain capabilities, such as detailed domain and IP address infrastructure lookups, are not available through the unauthenticated public MCP endpoint.

These capabilities are available with an authenticated NetAPI account, including limited access with a free account. Paid subscriptions provide higher request limits and additional capabilities.

Other operational factors that need to be considered include:

- Availability of the remote MCP server and its underlying services.
- Rate limits associated with individual tools.
- Usage limits associated with the AI application.
- The ability of the LLM to consistently select the appropriate tools.
- The repeatability and reproducibility of investigations performed using natural language.

While an LLM with MCP can be particularly valuable for interactive and exploratory investigations, traditional programmatic integrations may still be more suitable for workflows that require predictable execution, large-scale data processing, and consistent outputs.

### Human Oversight

One of the key takeaways from this tutorial is that the integration of LLMs with external security systems should be viewed as a means of augmenting the capabilities of security analysts rather than replacing their expertise and judgement.

For instance, the identification of an IP address in a compromised indicator feed can serve as a valuable starting point for an investigation. However, whether that IP address should be blocked on an organization's firewall is a decision that requires additional context, such as:

- The nature of the activity observed within the organization.
- The confidence and relevance of the threat intelligence.
- The potential business impact of blocking the IP address.
- The organization's incident response policies and procedures.

In my opinion, one of the most valuable applications of LLMs and MCP in the Cyber Security domain is reducing the manual effort associated with retrieving, correlating, and interpreting information from multiple systems, thereby allowing security analysts to dedicate more time to investigating threats and making informed decisions.

The objective should be to enable security analysts to make better-informed decisions, rather than delegating those decisions entirely to an LLM.

## Conclusion

In this tutorial, we explored the Model Context Protocol (MCP) and its application in the context of Cyber Threat Intelligence (CTI).

We integrated Claude Desktop with the remotely hosted NetAPI MCP server and explored six practical use cases, ranging from individual indicator reputation checks to investigations involving multiple MCP tools.

Throughout these exercises, we observed some interesting behaviours, including the automatic selection of additional tools, the utilization of information returned by one tool as input to another, and the reuse of intelligence retrieved earlier in a conversation.

In my experience working with security platforms, I have come across numerous scenarios where valuable information resides across multiple systems, and a considerable amount of effort goes into retrieving, transforming, and correlating this information.

While traditional approaches involving REST APIs, Python, ETL pipelines, and automation platforms continue to play an important role in addressing these challenges, LLMs coupled with MCP introduce another interesting approach - the ability to interact with these systems using natural language.

Imagine extending the concepts explored in this tutorial to other platforms within a Security Operations Center (SOC), such as SIEM, SOAR, EDR, Vulnerability Management, and Threat Intelligence Platforms. The possibilities are quite exciting!

Of course, it is equally important to understand the limitations of these technologies, independently validate the findings, and enforce appropriate security controls and human oversight.

I would encourage readers to experiment with the other tools exposed by the [NetAPI MCP server](https://netapi.com/help/mcp/) that we have not explored in this tutorial, as well as explore other MCP servers and their potential applications within their respective domains.

I hope you enjoyed reading this tutorial as much as I enjoyed putting it together. Please reach out via email if you have any questions, comments, or interesting ideas!