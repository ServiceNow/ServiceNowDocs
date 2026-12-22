---
title: Install Kubernetes Visibility Agent \(KVA\) Informer
description: You can install Kubernetes Visibility Agent Informer using either a Helm chart or the Kubernetes YAML file provided by ServiceNow.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/it-operations-management/discovery/cnov-deploy-install.html
release: australia
product: Discovery
classification: discovery
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 8
keywords: [Agent Client Collector, Kubernetes Visibility Agent Informer, Informer, Kubernetes, Visibility, installation, deployment, Cloud Native Operations for Visibility, CNO for Visibility]
breadcrumb: [Configure, Kubernetes discovery using Kubernetes Visibility Agent, Discovery for containerized resources, Discovery, ITOM Visibility, IT Operations Management]
---

# Install Kubernetes Visibility Agent \(KVA\) Informer

You can install Kubernetes Visibility Agent Informer using either a Helm chart or the Kubernetes YAML file provided by ServiceNow.

## Before you begin

Role required: none

## About this task

Kubernetes Visibility Agent supports Helm 4. Existing releases created with Helm 3 can be upgraded to Helm 4.

## Procedure

1.  Install Kubernetes Visibility Agent Informer using one of the following options.

    -   Install Kubernetes Visibility Agent Informer using a Helm chart.

        1.  Edit the Helm install command.
            1.  In the following command, replace NAMESPACE, INSTANCE\_NAME, and CLUSTER\_NAME with the relevant values and replace the HELM\_URL with the URL of the most recent version, provided in the [Kubernetes Visibility Agent \(formerly CNO for Visibility\) Helm Chart and Kubernetes YAML file releases \[KB1564347\]](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB1564347) article in the Now Support Knowledge Base.

                ```
                helm install -n NAMESPACE --set acceptEula=Y --set instance.name=INSTANCE_NAME --set clusterName="CLUSTER_NAME" {--set image.repository=COMPANY_REPO --set image.tag=COMPANY_TAG} {--set proxyUrl=http://proxy_host:proxy_port} k8s-informer HELM_URL
                ```

                **Note:**

                -   The curly brackets indicate that the code segments they surround are optional. Use these code segments if the image must be pulled from your organization’s image repository or if outgoing traffic from your cluster flows through a proxy.
                -   By passing `--set acceptEula=Y`, you agree to the End-User License Agreement. You can read the End-User License Agreement by extracting the EULA.pdf from informer-helm-&lt;VERSION\_NUMBER&gt;.tgz.
                -   If the Informer is installed in OpenShift, add the **openShift** parameter to the command and set it to `true`:

                    ```
                    helm install -n NAMESPACE --set acceptEula=Y --set instance.name=INSTANCE_NAME --set clusterName="CLUSTER_NAME" {--set image.repository=COMPANY_REPO --set image.tag=COMPANY_TAG} {--set proxyUrl=http://proxy_host:proxy_port} **\{--set openShift=true\}** k8s-informer HELM_URL
                    ```

                    **Note:** If the Informer is not installed in OpenShift, there is no need to set this parameter.

                -   If you use the Hybrid service maps to map resources both inside and outside the Kubernetes cluster, set the following parameters:

                    ```
                    --set bringIngressAddresses=true --set bringNodeExternalIPs=true --set discoverK8sServiceExternalIps=true --set openShift=true
                    ```

                -   Upgrading Existing Kubernetes Visibility Agent Informer from Helm 3 to Helm 4: When Helm 4 is installed on your system and you want to migrate an existing Kubernetes Visibility Agent Informer from Helm 3 to Helm 4, use the Server-Side Apply flag:

                    ```
                    helm upgrade k8s-informer <CHART_URL> --server-side=true [other flags] -n $NAMESPACE
                    ```

                    The `--server-side=true` flag explicitly migrates the Informer to Helm 4's Server-Side Apply model for improved conflict resolution.

            2.  If the cluster is hosted on Amazon EKS, Azure AKS, or Google GKE, add the **clusterResourceId** parameter and set it to the cloud resource ID of the cluster. You can also set this parameter later with the `helm upgrade` command. The Helm chart passes this value to the Informer deployment as the `CLUSTER_RESOURCE_ID` environment variable.

                ```
                --set clusterResourceId=CLUSTER_RESOURCE_ID
                ```

                For an EKS cluster, the cloud resource ID is the cluster ARN, in the format `arn:aws:eks:<region>:<account-id>:cluster/<cluster-name>`. For example:

                ```
                --set clusterResourceId=arn:aws:eks:us-east-1:<account-id>:cluster/<cluster-name>
                ```

                **Note:** Don't edit the `CLUSTER_RESOURCE_ID` environment variable directly on a deployment that you installed with Helm. The next `helm upgrade` resets it to the value of the **clusterResourceId** parameter.

            3.  In the command, configure additional settings as needed:
                -   [Configure informer pod memory limit and memory request](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/discovery/cnov-config-informer-memory.md)
                -   [Change the full discovery frequency in Kubernetes Visibility Agent](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/discovery/cnov-config-full-discovery-frequency.md)
                -   [Deactivate continuous discovery in Kubernetes Visibility Agent](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/discovery/cnov-config-continuous-discovery-off.md)
                -   Suppress frequent changes in the Kubernetes cluster to reduce the load on your instance. When this feature is active, the Informer does not report changes before the configured threshold rate back to the instance. For more information, see the [Suppressing frequent changes in Kubernetes clusters reported by Kubernetes Visibility Agent \(formerly CNO for visibility\) \[KB1580745\]](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB1580745) article in the Now Support Knowledge Base.
                -   Control the maximum number of full discoveries that informers can run on multiple clusters at the same time. For more information, see the [Scheduling Full Discoveries in Kubernetes Visibility Agent \(formerly CNO for Visibility\) \[KB1580250\]](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB1580250) article in the Now Support Knowledge Base.
                -   [Enabling application service maps](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/discovery/enabling-application-service-maps.md)
                -   Enable container image scanning with Syft scanner by adding the **runSyftScanner** parameter and setting it to `true`:

                    ```
                    --set runSyftScanner=true
                    ```

                    **Note:** Container image scanning with Syft scanner is only supported when installing the Informer using the Helm chart method. For more information, see [Enabling container image scanning with Syft scanner](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/discovery/enabling-software-decomposition-tool.md).

                -   If nodes in your cluster have taints, add tolerations so that the Informer pod can be scheduled on those nodes. Create a YAML file that contains the tolerations and pass it to the Helm install command with the **tolerations** parameter:

                    ```
                    --set-file tolerations=FILE_NAME
                    ```

        2.  Run the command.
    -   Install Kubernetes Visibility Agent Informer using the Kubernetes YAML file.
        1.  Download the Kubernetes YAML ZIP file provided in the [Kubernetes Visibility Agent \(formerly CNO for Visibility\) Helm Chart and Kubernetes YAML file releases \[KB1564347\]](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB1564347) article in the Now Support Knowledge Base.
        2.  Extract the k8s\_informer.yaml and EULA.pdf files from the ZIP file.
        3.  Edit the k8s\_informer.yaml file.
            -   Change the value of ACCEPT\_EULA to `"Y"`, as follows:

                ```
                - name: ACCEPT_EULA
                  value: "Y"
                ```

                **Note:** By changing the value to `"Y"`, you agree to the End-User License Agreement included in the EULA.pdf file.

            -   Replace all occurrences of &lt;NAMESPACE&gt; with the namespace in which you want to install the Informer.
            -   Replace all occurrences of &lt;INSTANCE\_NAME&gt; with the name of your instance, without the domain name.
            -   Replace &lt;CLUSTER\_NAME&gt; with the name of your cluster as it appears in the CMDB.
            -   If the cluster is hosted on Amazon EKS, Azure AKS, or Google GKE, set the `CLUSTER_RESOURCE_ID` environment variable to the cloud resource ID of the cluster. For example, for an EKS cluster:

                ```
                - name: CLUSTER_RESOURCE_ID
                  value: "arn:aws:eks:<region>:<account-id>:cluster/<cluster-name>"
                ```

            -   If the Informer is installed in OpenShift, change the value of the OPENSHIFT environment variable to `true`.
            -   [Enabling application service maps](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/discovery/enabling-application-service-maps.md)
        4.  If you use the Hybrid service maps to map resources both inside and outside the Kubernetes cluster, set the following parameters:

            ```
            - name: BRING_INGRESS_ADDRESSES value: "true" - name: BRING_NODE_EXTERNAL_IPS value: "true" - name: DISCOVER_K8S_SERVICE_EXTERNAL_IP value: "true" - name: OPENSHIFT value: "true" 
            ```

        5.  Run the command:

            ```
            kubectl apply -f k8s_informer.yaml
            ```

    **Important:** If another application, such as Discovery patterns or a Service Graph Connector, also discovers the cluster and you don't set a cluster resource ID when you install the Informer, your instance can't reconcile the cluster CI that the Informer creates with the cluster CI that the other application creates. Duplicate cluster CIs then appear in the Kubernetes Cluster \[cmdb\_ci\_kubernetes\_cluster\] table in the CMDB. For more information about this parameter, see the [Kubernetes Visibility Agent Advanced Configuration \[KB1648891\]](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB1648891) article in the Now Support Knowledge Base.

2.  Set the cluster resource ID from your instance.

    Role required: discovery\_admin or admin

    You can set or change the cluster resource ID without editing the Informer deployment. A value that you set in the Kubernetes Informer Parameters \[sn\_acc\_visibility\_kubernetes\_informer\_parameters\] table replaces the value set on the Informer deployment, and it persists across Helm upgrades.

    The Informer reads its parameters from this table each time it starts. When you create or update a record, your instance sends the new value to the Informer. By default, the Informer then updates its deployment and restarts its pod to apply the value. If self-patching is disabled, the Informer uses the new value, but its deployment isn't updated.

    1.  In the navigation filter, enter `sn_acc_visibility_kubernetes_informer_parameters.list`.

    2.  Select **New**.

    3.  On the form, fill in the fields.

        |Field|Description|
        |-----|-----------|
        |Name|`CLUSTER_RESOURCE_ID`|
        |Value|Cloud resource ID of the cluster. For an EKS cluster, use the cluster ARN, for example, `arn:aws:eks:us-east-1:<account-id>:cluster/<cluster-name>`.|
        |Informer|Informer to apply the parameter to. This field is required for the `CLUSTER_RESOURCE_ID` parameter.|

    4.  Select **Submit**.

    **Note:** If you delete the record, the Informer clears the cluster resource ID. The value from the Helm chart or YAML file is restored only when you run `helm upgrade` or apply the YAML file again.


## Result

Kubernetes Visibility Agent is deployed on the Kubernetes cluster and begins to stream data into your instance.

## What to do next

For information about Kubernetes Visibility Agent administration and troubleshooting, see the [Administrating and Troubleshooting Kubernetes Visibility Agent \(formerly CNO for Visibility\) \[KB1532614\]](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB1532614) article in the Now Support Knowledge Base.

-   **[Configure informer pod memory limit and memory request](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/discovery/cnov-config-informer-memory.md)**  
Set the memory limit and memory request of the Kubernetes Visibility Agent Informer pod.
-   **[Change the full discovery frequency in Kubernetes Visibility Agent](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/discovery/cnov-config-full-discovery-frequency.md)**  
Customize how often you want the Kubernetes Visibility Agent Informer to run a full discovery.
-   **[Deactivate continuous discovery in Kubernetes Visibility Agent](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/discovery/cnov-config-continuous-discovery-off.md)**  
Switch off continuous discovery by Kubernetes Visibility Agent if all you need is periodic snapshots of your cluster resources. If you have multiple clusters with frequent changes, deactivating continuous discovery reduces the load on your instance.
-   **[Display the Kubernetes cluster version in the CMDB](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/discovery/cnov-config-see-cluster-version.md)**  
Make the Kubernetes Visibility Agent Informer populate the relevant field in the cmdb\_ci\_kubernetes\_cluster CI to display the Kubernetes cluster version.
-   **[Configure server CI creation for Kubernetes nodes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/discovery/cnov-config-linux-server-ci.md)**  
Configure whether the Kubernetes Visibility Agent Informer creates a server CI for each Kubernetes node.
-   **[Enable automatic retirement for inactive Kubernetes cluster CIs](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/discovery/remove-inactive-cis.md)**  
Enable automatic retirement to update the status of inactive Kubernetes cluster configuration items \(CIs\) and all associated resources during full discovery cycles, so your CMDB reflects only active infrastructure.
-   **[Define include and exclude lists of Labels and Annotations](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/discovery/cnov-config-annotations-allowed.md)**  
In Kubernetes Visibility Agent, define include and exclude lists of Labels and Annotations in Kubernetes resources that the Informer pulls into the Configuration Management Database \(CMDB\).
-   **[Add custom Labels and Annotations to Kubernetes resources](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/discovery/cnov-config-add-custom-labels.md)**  
Add custom Labels and Annotations to all resources deployed by Kubernetes Visibility Agent in the Kubernetes cluster.
-   **[Upgrade Kubernetes Visibility Agent Informers remotely](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/discovery/cnov-informer-upgrade-remote.md)**  
Upgrade Kubernetes Visibility Agent Informer pods in Kubernetes clusters remotely from the ServiceNow Instance to avoid dependence on your Kubernetes admin. You can upgrade a single Informer or multiple Informers together.
-   **[Override Informer parameters from the Instance](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/discovery/cnov-params-override.md)**  
Control Kubernetes Visibility Agent Informer execution parameters from the ServiceNow Instance to avoid dependence on your Kubernetes admin.

**Parent Topic:**[Configuring Kubernetes Visibility Agent](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/discovery/cnov-configuring.md)

