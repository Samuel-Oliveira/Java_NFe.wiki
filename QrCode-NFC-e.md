# **QrCode NFC-e**

Exemplo da Função que retorna p QrCode para ser Utilizado na NFC-e.

			String qrCode = NFCeUtil.getCodeQRCode(
					chave, 
					versao, 
					ambiente, 
					cpfCnpj, 
					dtEmi, 
					valorNf, 
					valorICMS,
					digestValue, 
					idToken, 
					CSC, 
					urlCOnsulta);

Parâmetros:
- chave : Chave de Acesso da NFCe
- versao: Versão do QR Code. Atual : "100"
- ambiente : Identificação do Ambiente (1 – Produção, 2 – Homologação)
- cpfCnpj : Documento de Identificação do Consumidor (CNPJ/CPF)
- dhEmi : Data e Hora de Emissão da NFC-e Ex: 2016-10-06T10:55:33-03:00
- valorNF : Valor Total da NFC-e
- valorICMS : Valor Total ICMS na NFC-e
- digVal : Digest Value da NFC-e
- idToken : Identificador do CSC – Código de Segurança do Contribuinte no Banco de Dados da SEFAZ
- CSC : Código de Segurança do Contribuinte (antigo Token)
- urlConsulta : Url De Consulta da Nfc-e do Estado

