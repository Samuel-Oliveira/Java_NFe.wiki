# **CERTIFICADO DIGITAL**

Java-Nfe Trabalha com Certificados Digitais A1 e A3, e utiliza o Windows Para Gerenciar.

### **Lista De Certificados:**
Para Pegar a Lista de Certificados Digitais existentes:

	try {
			List<Certificado> certificados = CertificadoUtil.listaCertificados();
			for (Certificado certificado : certificados) {
				System.out.println("Nome Do Certificado:" + certificado.getNome());
				System.out.println("Dias Restantes para o Vencimento:" + certificado.getDiasRestantes());
				System.out.println("Vencimento:" + certificado.getVencimento());
			}
			
		} catch (NfeException e) {
			System.out.println("Erro:" + e.getMessage());;
		}

Essa Função Retorna a lista do Objeto Certificado:
Campos:
- Nome : String com o Nome da Alias do Certificado.
- DiasRestantes : Long com a quantidade De Dias restantes para o vencimento do certificado Digital.
- Vencimento : LOcalDate com a data do certificado Digital. 