# ECfOS GmbH - Azure Lighthouse

These offers give ECfOS GmbH delegated access to your Azure subscription through [Azure Lighthouse](https://learn.microsoft.com/azure/lighthouse/overview). Deploy one only if ECfOS GmbH has asked you to.

| Offer | Access | Deploy |
|---|---|---|
| **ECfOS GmbH - MSP Delegation** | Managed Cloud Services, ECfOS Support team | [![Deploy to Azure](https://aka.ms/deploytoazurebutton)](https://portal.azure.com/#create/Microsoft.Template/uri/https%3A%2F%2Fraw.githubusercontent.com%2Fjuan-luis%2Fecfos-lighthouse-templates%2Fmain%2FECfOS_MSP_Lighthouse.json) |
| **ECfOS GmbH - MSP Advanced Delegation** | Managed Cloud Services, ECfOS Engineering team | [![Deploy to Azure](https://aka.ms/deploytoazurebutton)](https://portal.azure.com/#create/Microsoft.Template/uri/https%3A%2F%2Fraw.githubusercontent.com%2Fjuan-luis%2Fecfos-lighthouse-templates%2Fmain%2FECfOS_MSP_Admin_Lighthouse.json) |
| **ECfOS GmbH - Monitoring (read-only)** | Cloud monitoring, Reader role only | [![Deploy to Azure](https://aka.ms/deploytoazurebutton)](https://portal.azure.com/#create/Microsoft.Template/uri/https%3A%2F%2Fraw.githubusercontent.com%2Fjuan-luis%2Fecfos-lighthouse-templates%2Fmain%2FECfOS_Monitoring_ReadOnly_Lighthouse.json) |

## Steps

1. Click **Deploy to Azure** for your offer.
2. Sign in with an account in **your** tenant that has the **Owner** role on the subscription.
3. Select the **subscription** and the region **Switzerland North** (only used for deployment metadata).
4. Select **Review + create**, then **Create**.

Repeat this for each subscription.

You can remove a delegation at any time in the Azure portal under **Service providers** > **Service provider offers**.
