# MDO for Delphi (Mercury Database Objects)

Este repositório contém uma versão modernizada do **Mercury Database Objects (MDO)**, adaptada e corrigida para compilar nativamente no **Delphi 12 (Athens)** (e versões mais recentes com suporte a Unicode) sem erros ou avisos de compilação.

O MDO é uma suíte de componentes de acesso nativo de alta performance para o banco de dados **Firebird**, muito querida por desenvolvedores de sistemas legados.

## 🚀 Melhorias e Adaptações (Delphi 12+)
* **Compatibilidade com Unicode:** Correções em métodos e propriedades para evitar os problemas silenciosos de conversão entre `PChar` (WideChar) e `AnsiChar` / `PByte`.
* **Aritmética de Ponteiros Segura:** Revisão completa dos buffers de cache (`FBufferCache`, `FOldBufferCache`) e passagem de registros usando o tipo moderno `TRecordBuffer` nativo da VCL.
* **Resolução de Ambiguidades de Overloads:** Ajustes em métodos herdados de `TDataSet` (como `GetFieldList` e `GetActiveBuf`).
* **Compilação Limpa:** 100% livre de erros (Errors), avisos (Warnings) e dicas (Hints) na IDE do Delphi 12.

## 🛠️ Como Instalar
1. Adicione a pasta `Source` ao Library Path do seu Delphi.
2. Abra o grupo de projetos ou o pacote em `Source` correspondente à sua IDE.
3. Compile o pacote de runtime (`RCLMDO2005.dpk`) e depois compile/instale o pacote de design-time (`DCLMDO2005.dpk`).

## ⚖️ Licença e Créditos
Este projeto é baseado no código-fonte original hospedado no SourceForge e é distribuído sob os termos da **Mozilla Public License 1.1 (MPL 1.1)**.

### Créditos Originais:
* **The Mercury Team** (info@mdolib.org) - Desenvolvedores originais do MDO.
* **Gregory H. Deatz** (gdeatz@hlmdd.com) - Autor do *FreeIBComponents*, no qual o MDO se baseia.
* **Inprise/Borland Corporation** - Pelo código do *InterBase Express (IBX)* liberado em julho de 2000.

---
*Modernizado com o objetivo de ajudar desenvolvedores a manter e ressuscitar sistemas legados robustos que utilizam a excelente parceria Delphi + Firebird.*