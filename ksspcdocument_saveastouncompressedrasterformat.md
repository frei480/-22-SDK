

## Please enable JavaScript to view this site.

# Справочная система SDK КОМПАС-3D

  * [Поделиться](javascript:hmWebHelp.closeTopNav\(\); "Share this Topic")
  * [Сайт АСКОН](https://ascon.ru/ "Сайт АСКОН")
  * КОМПАС-3D
    * [Видео](https://kompas.ru/publications/video "Видео")
    * [Статьи](https://kompas.ru/publications/articles/ "Статьи")
  * Ресурсы
    * [Форум](https://forum.ascon.ru/ "Форум пользователей")
    * [Поддержка](https://support.ascon.ru/request/ "Служба поддержки")
    * [ВКонтакте](https://vk.com/kompas_home "КОМПАС-3D ВКонтакте")
  * 


| [API интерфейсов. Версия 5](ag57940.md) > [Документ спецификация (Интерфейс ksSpcDocument) ](ksspcdocument.md) > [ksSpcDocument - методы ](ck1881939.md) SaveAsToUncompressedRasterFormat - Сохранить документ в растровый формат без сжатия | Scroll [ [ [ ](ck1718054.md "К следующему разделу")](ck1881939.md "На уровень выше")](ksspcdocument_saveastorasterformat.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksspcdocument.md)

Аналог данного метода при использовании API экспортных функций - [ksSaveAsToUncompressedRasterFormat](kssaveastouncompressedrasterformat.md).

Синтаксис Automation:

BOOL SaveAsToUncompressedRasterFormat(BSTR fileName, IDispatch* rasterPar));

Входные параметры:

| fileName | \- полное имя файла документа, |
| --- | --- |
| rasterPar | \- указатель на интерфейс [ksRasterFormatParam](ksrasterformatparam.md), определяющий параметры записи в растровый формат. |
  
Возвращаемое значение:

| TRUE | \- в случае удачного завершения. |
| --- | --- |
  
Примечание:

Метод позволяет сохранить документ спецификации в растровом формате без сжатия, с заданными свойствами: цветом, форматом (BMP, GIF, JPG, PNG, TIF, TGA, PCX, EMF и WMF) и т.п. Сохранение в WMF формат не поддерживается. При сохранении в WMF формате файл записывается в формате EMF.

Подробнее см. описание [ksRasterFormatParam](ksrasterformatparam.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |