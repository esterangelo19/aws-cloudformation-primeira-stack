# Estrutura de um Template CloudFormation

Um template CloudFormation normalmente contém as seguintes seções:

- **AWSTemplateFormatVersion**: Versão do formato do template.
- **Description**: Breve descrição do que o template faz.
- **Parameters**: Valores personalizados passados pelo usuário.
- **Resources**: Onde os recursos da AWS são definidos (parte mais importante).
- **Outputs**: Informações de saída, como IDs ou endpoints gerados.

Exemplo básico:
```yaml
AWSTemplateFormatVersion: '2010-09-09'
Description: Exemplo de Template Simples
Resources:
  MeuBucketS3:
    Type: AWS::S3::Bucket
    Properties:
      BucketName: meu-primeiro-bucket-cloudformation
```
