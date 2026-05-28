# Zero-to-Apollo Spoke

A walkthrough for standing up an **Apollo spoke Environment** running the **Apollo Control Plane** Module on your own Kubernetes cluster.

## What you'll end up with

At the end of this walkthrough you'll have:

- An Apollo Environment (the "spoke") registered against your Hub.
- The Apollo Control Plane installed on your cluster — the minimum set of Apollo Agents needed to manage Helm-chart-based Products in the spoke, including the [Helm Chart Operator](https://www.palantir.com/docs/apollo/core/spoke-control-plane#helm-chart-operator) (HCO) and the [`apollo-auth-broker`](https://www.palantir.com/docs/apollo/core/spoke-control-plane#apollo-auth-broker).
- A first Helm-based Product (`hello-apollo`) installed end-to-end via Apollo.

> **Recap of the architecture.** Your cluster is a *spoke*. It runs a small set of Apollo Agents (the Spoke Control Plane) that talk to a *Hub* and report state back. The Hub is what you log into in your browser. See the [Apollo architecture overview](https://www.palantir.com/docs/apollo/core/how-apollo-works/) for the full picture.

## Prerequisites

- A working **Apollo Hub** that you have access to.
- An Apollo user account with at least the [Environment creator role](https://www.palantir.com/docs/apollo/core/authorization#roles-for-environments-and-entities).
- A **Kubernetes cluster** you have cluster-admin on, satisfying the [Spoke Environment prerequisites](https://www.palantir.com/docs/apollo/managing-environments/spoke-environment-prerequisites/) — most notably any [CNCF-certified distribution ↗](https://www.cncf.io/certification/software-conformance/#logos), at least 3 compute nodes, ≥10 vCPU / 16 GB memory across the cluster, a default storage class, and persistent-volume support.
- Cluster egress IPs/CIDRs allowlisted for [ingress](https://www.palantir.com/docs/foundry/administration/configure-ingress/) to the hub via Apollo Control Panel -> Network Ingress.
- **`kubectl` configured** against that cluster.

---

## Step 1: Create the Apollo Environment

In the Apollo UI on your Hub:

1. Open **Environments** from the left menu, then click **New environment...** in the top right corner.
2. **Name** your Environment.
3. **Connection settings**: leave as **Agents connected** (the default). This tells Apollo that the Spoke Agents will connect directly to this Hub and that this Hub should issue Plans for the Environment. See [Configure Environment connection settings](https://www.palantir.com/docs/apollo/managing-environments/environment-connection-settings/) for the alternatives.
4. **Accreditation scheme** (under "Change requests will require approvals"): choose **Dev**.
   > ⚠️ This matters. The **Dev** accreditation auto-approves every [Change Request](https://www.palantir.com/docs/apollo/managing-changes/change-requests) for the Environment. **Standard** and the FedRAMP/IL tiers all require an external approver, and your bootstrap will stall waiting on approvals if you pick one of those. Pick **Dev** for the walkthrough; you can create a real Environment with a stricter accreditation later.
5. **Spoke Control Plane Module** (under "The apollo Control Plane Module will be installed"): Keep as-is. This Module ships the Helm Chart Operator, `apollo-auth-broker`, and `expected-state-k8s` together so you don't have to wire them up Product-by-Product.
6. Click through to **Set initial roles**, assign Artifact Registries if you have them (this can be skipped for a first run), and finish the workflow.

> 💡 **Cluster sizing.** A **3-node cluster** is what the Spoke Control Plane is designed for. Several Spoke Agents enforce **pod anti-affinity** so their replicas land on distinct nodes — fewer than 3 nodes will leave some pods stuck `Pending` with `didn't match pod affinity/anti-affinity rules` events. Single-node is possible but requires extra config overrides on the multi-replica Agents; the rest of this walkthrough assumes 3 nodes.

---

## Step 2: Download the manifest and apply it to your cluster

After the Environment is created, the Overview tab will show a banner stating the Environment has never connected. Click **Environment setup guide** (also available under the **Actions** dropdown → **Environment setup steps**).

Follow the prompts — you'll download an initial Kubernetes manifest and apply it with `kubectl`. Concretely:

1. Download `manifest.yaml` from the setup guide.
2. Apply it:

   ```bash
   kubectl apply -f manifest.yaml
   ```

   The manifest installs the Helm Chart Operator along with the namespace, ServiceAccount, RBAC bindings, and a bootstrap Secret it needs to authenticate to the Hub. HCO is the first service installed; it then drives installation of the rest of the Spoke Control Plane.

3. Watch the Agent pods come up:

   ```bash
   kubectl get pods --all-namespaces -o wide -w
   ```

   You're looking for all Agent pods to reach `Running` and `Ready`. If any sit `Pending` with `didn't match pod affinity/anti-affinity rules` events, you almost certainly don't have 3 schedulable nodes.

---

## Step 3: Confirm the Spoke Control Plane reports in

Back on the Environment's **Overview** tab, you should see:

- A green check next to each Apollo Agent as it reports in.
- The control-plane Entities (`helm-chart-operator`, `apollo-auth-broker`, `expected-state-k8s`) appear and progress through their lifecycle states.

This typically takes 1–5 minutes after the manifest is applied. Once everything is green, the Environment is fully managed and ready to take Helm-chart Products.

---

## Step 4: Install and configure the Apollo CLI

Publishing a Product to Apollo requires the [Apollo CLI](https://www.palantir.com/docs/apollo/apollo-getting-started/apollo-cli-getting-started/), so set it up before continuing.

1. **Download the CLI.** In the Apollo UI, open **Hub Settings** in the left sidebar (bottom left) → **Download**, pick your OS, and save the binary somewhere stable (e.g. `~/Downloads/apollo-cli` or somewhere on your `$PATH`).

2. **Make it executable:**

   ```bash
   chmod +x ./apollo-cli
   ```

3. **Create a Bearer Token.** In the Apollo UI, go to `https://<your-hub>.palantirapollo.com/multipass/app` → **User Settings** → **Tokens** → **+ Create token**. Save the token value somewhere safe — you won't be able to retrieve it again.

4. **Configure the CLI.** Run `./apollo-cli configure` and answer the prompts:

   ```bash
   $ ./apollo-cli configure
   Apollo URL [None]: https://<your-hub>.palantircloud.com
   Apollo token provider: static
   Apollo bearer token [None]: <paste your Multipass token here>
   ```

   Leave the client ID / client secret fields blank — you're authenticating with a Bearer Token. The other prompts can be left at their defaults.

5. **Verify** the CLI is configured correctly by listing the Environments on your Hub:

   ```bash
   ./apollo-cli environment list
   ```

   You should see your spoke Environment in the output. If you get an auth error, re-run `./apollo-cli configure`.

See [Getting started with the Apollo CLI](https://www.palantir.com/docs/apollo/apollo-getting-started/apollo-cli-getting-started/) if you need more detail or want to set up a service account instead of a Bearer Token.

---

## Step 5: Publish and install your first Helm chart

You're going to publish [`hello-apollo`](https://github.com/ucabvas/hello-apollo) as a Product on your Hub, create the Kubernetes namespace to install it into, then install it as an Entity. The chart is hosted at `https://ucabvas.github.io/hello-apollo` with name `hello-apollo` and version `0.0.19`, so the Apollo Maven coordinate becomes `com.palantir.demo:hello-apollo:0.0.19`.

### 5.1 Publish the Product to your Hub via the CLI

1. **Initialize the Apollo Product manifest** from the upstream Helm chart:

   ```bash
   ./apollo-cli product-release helm-chart init \
     --name hello-apollo \
     --version 0.0.23 \
     --repository-url "https://ucabvas.github.io/hello-apollo" \
     --maven-coordinate "com.palantir.demo:hello-apollo:0.0.23" \
     --output-dir .
   ```

   This writes a `manifest.yml` into the current working directory containing the Apollo metadata Apollo needs to manage the chart.

2. **Create the Product Release** on your Hub from that manifest:

   ```bash
   ./apollo-cli product-release create --manifest "manifest.yml"
   ```

   This registers the Product (`com.palantir.demo:hello-apollo`) and the Release (`0.0.19`) in your Hub's Product catalog. Apollo will resolve the chart artifact itself from the repository URL at install time, so nothing else needs uploading.

3. **Verify** the Product is registered:

   ```bash
   ./apollo-cli product list | grep hello-apollo
   ```

See [Creating Helm chart Releases](https://www.palantir.com/docs/apollo/managing-products/publishing-helm-charts) for the full reference, including how to publish from a local `.tgz` if your machine can't reach the Helm repository.

### 5.2 Create the Kubernetes namespace via the UI

Apollo operators manage namespaces as first-class objects, so the right way to create one is through Apollo — not by `kubectl create ns`.

1. In your Environment, open the **Settings** tab → **K8s Namespaces**.
   > 💡 If you don't see the **K8s Namespaces** section, the Spoke Control Plane isn't fully up yet. The section only appears once the `K8s namespace agent` has reported to your Hub (see [Step 3](#step-3-confirm-the-spoke-control-plane-reports-in)). Give it another minute and refresh.
2. Click **New K8s Namespace**.
3. Enter `hello-apollo` as the name (and an optional description). The name must be a valid [RFC 1123 DNS label ↗](https://kubernetes.io/docs/concepts/overview/working-with-objects/names/#dns-label-names) — lowercase, hyphens allowed, no underscores or capitals.
4. Submit. This creates a Change Request, which **auto-approves** because the Environment is **Dev**-accredited. Apollo then issues a Plan that creates the namespace in your cluster.

Within a few seconds the namespace should appear as healthy in the **K8s Namespaces** list and exist on your cluster:

```bash
kubectl get ns hello-apollo
```

See [Create and delete a Kubernetes namespace](https://www.palantir.com/docs/apollo/managing-k8s-namespaces/create-delete-k8s-namespace) for the full reference.

### 5.3 Create and assign the `docker.io` Artifact Registry

The `hello-apollo` chart pulls its container image from `docker.io/ucabvas/hello-apollo`. Before HCO can install the chart, your Hub needs to know about that registry and the Environment needs to be granted access to it. In Apollo, that's modeled as an [Artifact Registry](https://www.palantir.com/docs/apollo/managing-artifact-registries/overview) — a Hub-level OCI registry definition that you then assign to one or more Environments.

#### 5.3.1 Create the Artifact Registry on the Hub

1. In the Apollo UI, open **Hub Settings** in the left sidebar → **Artifact Registries** section → click **New registry**.
2. **Registry URL**: enter `docker.io`. (The URL format is `registry.domain.com:port`; the port defaults to `:443` if omitted.)
3. **Display name** (optional): `Docker Hub` — useful so other users of the Hub can find it later.
4. **Registry type**: select **OCI**.
5. **Credentials**: tick **Artifact Registry does not require credentials** — Docker Hub serves `ucabvas/hello-apollo` publicly, so no username/password is needed.
   > ⚠️ Only use the no-credentials path for genuinely public registries (`docker.io`, `quay.io`, etc.). For anything private — including Docker Hub repositories behind a paid plan — provide basic-auth credentials instead.
6. Submit. You'll be prompted to **Set roles** for the new registry. You must do this within five minutes of creation, otherwise you'll lose the ability to manage it.
   - Assign yourself (or a team you belong to) the **Artifact Registry administrator** role so you can edit credentials and details later.
   - Assign **Artifact Registry assigner** to any team that will need to attach this registry to Environments. For a solo bootstrap, granting your own team both roles is fine.

Full reference: [Create a new Artifact Registry](https://www.palantir.com/docs/apollo/managing-artifact-registries/create-artifact-registry).

#### 5.3.2 Assign the Artifact Registry to your Environment

1. Go back to your Environment → **Settings** tab → **Artifact Registries**.
2. Click **Add registry**, pick **Docker Hub** (the registry you just created) from the list, and click **Submit**.
3. This opens a [Change Request](https://www.palantir.com/docs/apollo/managing-changes/change-requests) which **auto-approves** because the Environment is **Dev**-accredited. Apollo then issues a Plan that propagates the registry's configuration to the Spoke Control Plane.
4. Wait for the registry's status on the **Artifact Registries** tab to transition from **Pending** to **Connected**. This usually takes <1 minute on a healthy spoke.
   > 💡 If the status sticks at **Disconnected**, the most common cause is a credentials mismatch — re-check the registry's credentials in the Hub-level Artifact Registries section. For a public `docker.io` registry with no auth, it almost always means the spoke's egress can't reach `docker.io` (you may need to allow egress to Docker Hub's CDN from your cluster's network policy).

Full reference: [Assign an Artifact Registry to an Environment](https://www.palantir.com/docs/apollo/managing-artifact-registries/assign-artifact-registry).

Once the registry shows **Connected**, you can install the `hello-apollo` Entity.

### 5.4 Install the Product as an Entity in your Environment

Back in the Apollo UI:

1. Open your Environment → **Actions** → **Manage Entities & Modules** → **Install Entities**.
2. Fill out the form (full reference: [Adding and managing Entities](https://www.palantir.com/docs/apollo/managing-entities/add-and-edit-entities)):
   - **Product**: `hello-apollo`.
   - **Name**: pre-filled from the Product; make it unique in the Environment.
   - **K8s namespace**: pick **`hello-apollo`** from the dropdown (the namespace you created in [§5.2](#52-create-the-kubernetes-namespace-via-the-ui)). This value cannot be changed after the Entity is created.
   - **Minimum supported version**: `0.0.23`.
   - **Manual overrides**: required, but can be left as `overrides: {}` for each version block.
3. Submit. Because the Environment is **Dev**-accredited, the Change Request auto-approves and Apollo generates a Plan immediately. HCO then runs `helm install` against your cluster.

Verify from the command line:

```bash
kubectl get pods -n hello-apollo
```

You should see the chart's pods running. The Entity's state in the Apollo UI should reach "Up to date" / "Healthy".

---

## You're done

You now have:

- An Apollo-managed spoke registered with your Hub.
- The Apollo Control Plane running and healthy.
- A namespace created and managed by Apollo.
- A first Helm-based Product published to your Hub and installed end-to-end through Apollo.

From here you can iterate by publishing more Products with the CLI, creating more namespaces, layering in configuration overrides, deploying [modules](https://www.palantir.com/docs/apollo/managing-modules/create-module/), and exploring [Maintenance windows](https://www.palantir.com/docs/apollo/managing-products/product-maintenance-window) and [Release Channels](https://www.palantir.com/docs/apollo/managing-release-channels/overview/).
