<img alt="eFTI4ALL" height="35" src="https://efti4all.eu/wp-content/uploads/2024/11/eft4all-logo-color@2x-1.png"> &nbsp;&nbsp; <img alt="Digilogistika Keskus" height="40" src="https://dlk.ee/wp-content/uploads/2020/12/cropped-634328faa26e3f71d35b6651_DLKlogo-e1700323210714-1-250x61.png"> &nbsp;&nbsp; <img alt="Co-funded by EU" height="35" src="https://efti4eu.eu/wp-content/uploads/2023/09/EN_Co-fundedbytheEU_RGB_POS-2048x457.png"> &nbsp;&nbsp; <img alt="eFTI4EU" height="35" src="https://efti4eu.eu/wp-content/uploads/2023/09/logo.png"> &nbsp;&nbsp; 

<img alt="eFTI4LIVE" height="35" src="https://efti4live.eu/wp-content/uploads/2025/11/EFTI4LIVE-logo-color_1@4x.png"> &nbsp;&nbsp; <img alt="Pikker Development" height="30" src="img/pikker_logo_black.png">

<style>
  .efti-onboarding-banner {
    position: fixed;
    left: 0;
    right: 0;
    bottom: 0;
    z-index: 9999;
    box-sizing: border-box;
    padding: 0.85rem 1.25rem;
    background: linear-gradient(120deg, #155799, #159957);
    color: #fff;
    text-align: center;
    font-size: 0.95rem;
    box-shadow: 0 -2px 12px rgba(0, 0, 0, 0.25);
  }

  .efti-onboarding-banner a {
    display: inline-block;
    margin-left: 0.75rem;
    padding: 0.4rem 1rem;
    background: #fff;
    color: #155799;
    border-radius: 4px;
    font-weight: 600;
    text-decoration: none;
    white-space: nowrap;
  }

  .efti-onboarding-banner a:hover {
    background: #f2f2f2;
    text-decoration: none;
  }

  body {
    padding-bottom: 4.5rem;
  }

  .efti-onboarding-card {
    box-sizing: border-box;
    margin: 1.5rem 0;
    padding: 1.5rem 1.75rem;
    background: linear-gradient(135deg, #e8f5ee 0%, #e6effa 100%);
    border: 1px solid #cfe3d8;
    border-left: 6px solid #159957;
    border-radius: 6px;
    box-shadow: 0 2px 8px rgba(21, 87, 153, 0.08);
  }

  .efti-onboarding-card .efti-onboarding-cta {
    display: inline-block;
    margin-top: 0.75rem;
    padding: 0.6rem 1.25rem;
    background: linear-gradient(120deg, #155799, #159957);
    color: #fff;
    border-radius: 4px;
    font-weight: 600;
    text-decoration: none;
  }

  .efti-onboarding-card .efti-onboarding-cta:hover {
    opacity: 0.9;
    color: #fff;
    text-decoration: none;
  }
</style>

<div class="efti-onboarding-banner">
  Want to integrate with the eFTI TestBed?
  <a href="https://forms.cloud.microsoft/pages/responsepage.aspx?id=216EV8v_1kyz2FCUBP-CnB5cJKWx6uFEvDvWCqyjINVURE5DMU9CT1JESkIyNDYyWFBPUUUwV0dMSS4u&route=shorturl">Fill out the access request form</a>
</div>

## Introduction

**eFTI TestBed** is a playground for eFTI project member states.
It provides an environment for testing implementations of eFTI Gate, Platform and Authority systems.
It was developed as part of the eFTI4ALL project.

The **eFTI TestBed** includes:
- **Gate** (with **Admin Panel**)
- **Demo Platform**
- **Demo Authority UI**

The **Gate** is compliant with the eFTI regulations and compatible with the [*reference implementation*](https://github.com/EFTI4EU/reference-implementation), although it does not use the *reference implementation* internally.

The **Demo Platform** a simplified eFTI platform interface that can upload identifiers to the **Gate** and respond to **Gate** requests. It is **not** a fully functioning *TMS system*.

The **Demo Authority UI** provides a simple user interface for creating eFTI competent authority requests. It does **not** include an authority application backend.

The **Admin Panel** is not an official part of the eFTI Gate, but it significantly simplifies usage and integration.
It provides visibility into the internal processes of the **Gate**.

The **eFTI TestBed** is available at: [https://eu-ee32.eftisandbox.eu/](https://eu-ee32.eftisandbox.eu/)

The **eu-ee32** public IP: 77.42.44.136

The **eu-ee31** public IP: 46.62.227.86

## Onboarding

<div class="efti-onboarding-card">
  <p>If you want to integrate with the eFTI TestBed, please fill out the access request form.</p>
  <a class="efti-onboarding-cta" href="https://forms.cloud.microsoft/pages/responsepage.aspx?id=216EV8v_1kyz2FCUBP-CnB5cJKWx6uFEvDvWCqyjINVURE5DMU9CT1JESkIyNDYyWFBPUUUwV0dMSS4u&route=shorturl">eFTI TestBed Access Request Information Form</a>
  <p style="margin-top: 1rem; margin-bottom: 0;">After submitting your request, you will receive credentials for a user account with access to the <strong>Admin Panel</strong>. For any additional questions, you can contact <a href="mailto:support@dlk.ee">support@dlk.ee</a>.</p>
</div>

## Integrations
- [For Gates](#for-gates)
- [For Platforms](#for-platforms)
  - [REST API](#rest-api)
  - [eDelivery](#edelivery)
- [For Authorities](#for-authorities)

> [!IMPORTANT]
> eFTI4ALL testbed supports 2 schema versions - reference implementation's and FTI beta v1.0. As the FTI beta v1.0 is the
> latest version published by DG MOVE, we strongly recommend using this schema for integrations. 

## For Gates
Since gates only communicate with each other through **eDelivery**, you must support all 8 of the message types:
- [FTI004 FTI004UploadIdentifierRequest](https://github.com/digilogistika/efti-testbed/blob/main/xsd/FTI004/FTI004s.xsd)
- [FTI009 FTI009GetCmdsRequest](https://github.com/digilogistika/efti-testbed/blob/main/xsd/FTI009/FTI009s.xsd)
- [FTI010 FTI010GetCmdsResponse](https://github.com/digilogistika/efti-testbed/blob/main/xsd/FTI010/FTI010s.xsd)
- [FTI019 FTI019SearchIdentifierRequest](https://github.com/digilogistika/efti-testbed/blob/main/xsd/FTI019/FTI019s.xsd)
- [FTI021 FTI021SearchIdentifierResponse](https://github.com/digilogistika/efti-testbed/blob/main/xsd/FTI021/FTI021s.xsd)
- [FTI025 FTI025LodgeFollowUpCommRequest](https://github.com/digilogistika/efti-testbed/blob/main/xsd/FTI025/FTI025s.xsd)
- [FTI029 FTI029UploadIdentifierResponse](https://github.com/digilogistika/efti-testbed/blob/main/xsd/FTI029/FTI029s.xsd)
- [FTI030 FTI030LodgeFollowUpCommResponse](https://github.com/digilogistika/efti-testbed/blob/main/xsd/FTI030/FTI030s.xsd)

The **Gate's** eDelivery endpoint is: `https://eu-ee32.eftisandbox.eu/services/msh`.

For eDelivery integration, both parties must exchange certificates.
Make sure your Gate's certificate is configured in the **Admin Panel**.
The certificate of the **eFTI TestBed Gate** is visible under the `This gate details` view.

After integration you are able to configure your gates and manage their users from the **Admin panel**. Additionally, you can make identifier and dataset queries from the **Demo Authority UI**.

Example **identifiers** to query: 006EST, 080EST

Example **UIL** to query dataset:
- **Gate ID**: EU-EE32
- **Platform ID**: demo
- **Dataset ID**: 9efaf791-3898-4062-9b9f-4efbc12501d6

### Automated testing
Admins can execute automated tests against integrated gates using a single identifier. This tool sequentially triggers an identifier query, a dataset query, and a follow-up message, generating a report detailing test case success and execution latency.

## For Platforms
As a platform you have **two** ways to connect with the **eFTI TestBed**:
- [**REST API**](#rest-api)
- [**eDelivery**](#edelivery)

You can choose either approach, but we strongly recommend the **REST API** since it is (a lot) faster and easier to implement.
If needed, you can also use both.

Messages exchanged between the platform and the **Gate** must conform to the  [**eFTI schemas**](https://github.com/digilogistika/efti-testbed/tree/main/xsd).

When a consignment is created on the platform, an **identifiers set** should be sent to the **Gate**.
The structure of the **identifier set** is defined in [this **XSD**](https://github.com/digilogistika/efti-testbed/blob/main/xsd/FTI004/FTI004s.xsd).
To simplify integration there are 2 allowed message types that the gate accepts:
1. `ParameterIDSetCriteria` (part of `FTI004UploadIdentifierRequest`)
2. `FTI004UploadIdentifierRequest`

We recommend using the first message type as it is smaller and easier to construct

When an authority queries a consignment through the **Gate**, the platform must respond with the consignment dataset based on the requested **subsets**.
The dataset structure and subset-dependent fields are defined in [this **XSD**](https://github.com/digilogistika/efti-testbed/blob/main/xsd/eFTI%20XM%20SubMap/eFTIXMa.xsd).

> [!NOTE]
> The FTI beta v1.0 schema does not define field `status` (Mandatory/Conditional/Optional) which is a known limitation of the latest schema. 

**Subsets** can be thought of as access rights that define which data an authority is allowed to request.
For example, if an authority has subset `EU01`, it can only access the data fields defined for `EU01`.

After integration you are able to configure your platforms, manage their users and view consignments from the **Admin panel**. 
Furthermore, you can query identifiers and datasets from your platforms from the **Demo Authority UI**.

### REST API
For **REST API** integration, your platform must:
- Expose **two endpoints**
- Send **one request** to the **Gate**

The endpoints your platform must expose are documented in this [**OpenAPI** specification](https://demo-platform.eu-ee32.eftisandbox.eu/v1/openapi).

The **Gate** endpoint used by platforms is documented in this [**OpenAPI** specification](https://eu-ee32.eftisandbox.eu/v1/openapi) under the `For Platforms` section.

To verify that the Gate can reach your platform, a ping can be triggered via platform admin.

Authentication with REST API is done by using Basic token in the header of the request. 
Example of the Authorization header with email abc@example.com and pass 1234 construct the header like so:

```
Authorization: Basic base64Encode(abc@example.com:1234)
a.k.a
Authorization: Basic YWJjQGV4YW1wbGUuY29tOjEyMzQ=
```

### eDelivery
For **eDelivery** integration, your platform must implement an eDelivery endpoint capable of handling the following eFTI messages:
- [FTI004 FTI004UploadIdentifierRequest](https://github.com/digilogistika/efti-testbed/blob/main/xsd/FTI004/FTI004s.xsd)
- [FTI009 FTI009GetCmdsRequest](https://github.com/digilogistika/efti-testbed/blob/main/xsd/FTI009/FTI009s.xsd)
- [FTI010 FTI010GetCmdsResponse](https://github.com/digilogistika/efti-testbed/blob/main/xsd/FTI010/FTI010s.xsd)
- [FTI025 FTI025LodgeFollowUpCommRequest](https://github.com/digilogistika/efti-testbed/blob/main/xsd/FTI025/FTI025s.xsd)
- [FTI029 FTI029UploadIdentifierResponse](https://github.com/digilogistika/efti-testbed/blob/main/xsd/FTI029/FTI029s.xsd)
- [FTI030 FTI030LodgeFollowUpCommResponse](https://github.com/digilogistika/efti-testbed/blob/main/xsd/FTI030/FTI030s.xsd)

The **Gate's** eDelivery endpoint is: `https://eu-ee32.eftisandbox.eu/services/msh`.

For eDelivery integration, both parties must exchange certificates.
Make sure your Gate's certificate is configured in the **Admin Panel**.
The certificate of the **eFTI TestBed Gate** is visible under the `This gate details` view.

### Automated testing
Admins can execute automated performance tests for platforms using a single Dataset ID. This tool sequentially triggers a dataset query, and a follow-up message, generating a report detailing test case success and execution latency.

## For Authorities
Authorities can integrate with the **Gate** using a simple **REST API**.
Other integration types are not currently planned for the **eFTI TestBed**.

The available authority endpoints are documented in this [**OpenAPI** specification](https://eu-ee32.eftisandbox.eu/v1/openapi) under the `For Authorities` section.

After integration you are able to configure your authorities and manage their users from the **Admin panel**. In addition, you can make identifier and dataset queries from the **Demo Authority UI**.


Example **identifiers** to query: 006EST, 080EST

Example **UIL** to query dataset:
- **Gate ID**: EU-EE32
- **Platform ID**: demo
- **Dataset ID**: 9efaf791-3898-4062-9b9f-4efbc12501d6

## Integrators
The following lists outline current member states and platform providers active or onboarding in the eFTI TestBed environment.

### Integrated gates
- **Austria**
- **Finland**
- **Italy**
- **France**
- **Lithuania**
- **Germany**
- **Luxembourg**
- **Sweden**
- **Spain**
- **Greece**

### Integrated platforms
- **Ybil**
- **Edisoft**
- **Cargoson**
- **Abona**
- **GBK Trusted Partner**
- **NeoGLS**
