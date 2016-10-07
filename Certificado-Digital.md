# **CERTIFICADO DIGITAL**

Java-Nfe Trabalha com Certificados Digitais A1 e A3, e utilizando o Repositório do Windows ou Arquivos .PFX(Somente A1).

### **Lista De Certificados Repositório do Windows:**
Para Pegar a Lista de Certificados Digitais existentes:

	try {
			List<Certificado> certificados = CertificadoUtil.listaCertificadosWindows();
			for (Certificado certificado : certificados) {
				System.out.println("Nome Do Certificado:" + certificado.getNome());
				System.out.println("Dias Restantes para o Vencimento:" + certificado.getDiasRestantes());
				System.out.println("Vencimento:" + certificado.getVencimento());
			}
			
		} catch (NfeException e) {
			System.out.println("Erro:" + e.getMessage());;
		}

### **Certificado Digital Através de Arquivo .pfx:**
Passe como Parâmetros : 
- Caminho do PFX
- Senha do Certificado

		Certificado certificado = CertificadoUtil.certificadoPfx("c:/sra/nfe/certificado/certificado.pfx", "123456");

Essas Funções Retornam o Objeto Certificado:
Campos:
- Nome : String com o Nome da Alias do Certificado.
- DiasRestantes : Long com a quantidade De Dias restantes para o vencimento do certificado Digital.
- Vencimento : LOcalDate com a data do certificado Digital. 
- Valido : Boolean que informa se o certificado é válido ou não.