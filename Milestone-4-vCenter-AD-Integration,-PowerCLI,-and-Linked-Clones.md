# Chronological Documentation

## Milestone 4.1: Setting up Enterprise root CA in AD using PowerShell
* `Install-WindowsFeature ADCS-Cert-Authority`
* `Install-AdcsCertificationAuthority -CAType EnterpriseRootCA -CryptoProviderName "RSA#Microsoft Software Key Storage Provider" -KeyLength 2048 -HashAlgorithmName SHA256 -ValidityPeriod Years -ValidityPeriodUnits 5 -CACommonName nicolas-DC1-CA`
  * Referenced [this resource](https://www.onkelx.nl/2017/07/28/install-and-configure-active-directory-certificate-authority-using-powershell/)
