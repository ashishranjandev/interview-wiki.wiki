```mermaid
---
title: Datasource Decorator PseudoCode
---
classDiagram


class DataSource
<<interface>> DataSource
DataSource : +writeData()
DataSource : +readData()

class DataSourceBaseDecorator

DataSource <|-- DataSourceBaseDecorator

DataSourceBaseDecorator : +DataSource wrapee
DataSourceBaseDecorator : +writeData()
DataSourceBaseDecorator : +readData()

class EncryptionDecorator
EncryptionDecorator <|-- DataSourceBaseDecorator
EncryptionDecorator : +writeData()
EncryptionDecorator : +readData()

note for CompressionDecorator "writeData() would encrypt the data and then call writeData() of wrapee class"
note for CompressionDecorator "read() would decrypt the data and then call read() of wrapee class"

class CompressionDecorator
CompressionDecorator <|-- DataSourceBaseDecorator
CompressionDecorator : +writeData()
CompressionDecorator : +readData()

```