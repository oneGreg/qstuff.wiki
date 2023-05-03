##

https://fontawesome.com/icons/categories/text-formatting
https://fontawesome.com/icons/table-cells?f=classic&s=solid
https://fontawesome.com/icons/table-cells-large?f=classic&s=solid
https://fontawesome.com/icons/wrench?f=classic&s=solid

https://fontawesome.com/icons/unlock?f=classic&s=solid
https://fontawesome.com/icons/list-check?f=classic&s=solid



## highlight text in table
```
for (int index = 0; index < model->columnCount(); index++)
{
    QList<QStandardItem*> foundLst = model->findItems("YourText", Qt::MatchExactly, index); 
    int count = foundLst.count();
    if(count>0)
    {
            for(int k=0; k<count; k++)
            {
                 QModelIndex modelIndex = model->indexFromItem(foundLst[k]);
                 qDebug()<< "column= " << index << "row=" << modelIndex.row();
                ((QStandardItemModel*)modelIndex.model())->item(modelIndex.row(),index)->setData(QBrush(Qt::green),Qt::BackgroundRole);
            }
    }
}

```

## read file line by line
```
QFile inputFile(fileName);
if (inputFile.open(QIODevice::ReadOnly))
{
  QIODevice* device;
  QTextStream in(&device);
  QString line;
  while (in.readLineInto(&line)) {
  // ...
}
```
## qt-c-get-json-request
```
// https://stackoverflow.com/questions/66016869/qt-c-get-json-request#

#include <QCoreApplication>
#include <QJsonArray>
#include <QJsonDocument>
#include <QJsonObject>
#include <QNetworkAccessManager>
#include <QNetworkReply>

class Client: public QObject{
public:
    void startRequest(){
        const QUrl json("https://www.seismicportal.eu/fdsnws/event/1/query?limit=100&format=json");
        QNetworkRequest request;
        request.setUrl(json);
        request.setRawHeader("Content-Type", "application/json");
        request.setRawHeader("Accept", "application/json");
        QNetworkReply *reply = mNetworkManager.get(request);
        connect(reply, &QNetworkReply::finished, this, &Client::processRequest);
    }
private:
    void processRequest(){
        QNetworkReply * reply = qobject_cast<QNetworkReply *>(sender());
        if(!reply) return;

        QJsonDocument document = QJsonDocument::fromJson(reply->readAll());
        QJsonObject object = document.object();
        QJsonValue type = object["type"].toString();
        QJsonArray featuresArray = object["features"].toArray();
        qDebug() << type << featuresArray;
        reply->deleteLater();
    }
    QNetworkAccessManager mNetworkManager;
};

int main(int argc, char *argv[])
{
    QCoreApplication a(argc, argv);

    Client client;
    client.startRequest();

    return a.exec();
}
```
