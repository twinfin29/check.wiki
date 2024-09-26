================

import com.azure.identity.DefaultAzureCredentialBuilder
import com.azure.security.keyvault.secrets.SecretClientBuilder
import com.azure.security.keyvault.secrets.models.KeyVaultSecret

object KeyVaultSecretRetrieval {
  def main(args: Array[String]): Unit = {
    // Key Vault URL
    val keyVaultUrl = "https://<your-key-vault-name>.vault.azure.net/"

    // Build SecretClient using DefaultAzureCredential for authentication
    val secretClient = new SecretClientBuilder()
      .vaultUrl(keyVaultUrl)
      .credential(new DefaultAzureCredentialBuilder().build())
      .buildClient()

    // Secret name in the Key Vault
    val secretName = "my-client-secret"

    // Retrieve the secret
    val secret: KeyVaultSecret = secretClient.getSecret(secretName)

    // Print the secret value
    println(s"The secret value for '$secretName' is: ${secret.getValue}")
  }
}

====================