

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


| [API интерфейсов. Версия 5](ag57940.md) > [Текстовый документ (Интерфейс ksDocumentTxt) ](ksdocumenttxt.md) > [ksDocumentTxt - методы ](ksdocumenttxt_methods.md) SaveAsToUncompressedRasterFormat - Сохранить документ в растровый формат без сжатия | Scroll [ [ [ ](ck1888293.md "К следующему разделу")](ksdocumenttxt_methods.md "На уровень выше")](ksdocumenttxt_saveastorasterformat.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksdocumenttxt.md)

Аналог данного метода при использовании API экспортных функций - [ksSaveAsToUncompressedRasterFormat](kssaveastouncompressedrasterformat.md).

Синтаксис Automation:

BOOL SaveAsToUncompressedRasterFormat (BSTR fileName, LPDISPATCH rasterPar);

Входные параметры:

| fileName | \- полное имя файла документа, |
| --- | --- |
| rasterPar | \- Указатель на интерфейс [ksRasterFormatParam](ksrasterformatparam.md), определяющий параметры записи в растровый формат. |
  
Возвращаемое значение:

| TRUE | \- в случае успеха, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Примечания:

Метод позволяет сохранить присланный документ в растровом формате (BMP, GIF, JPG, PNG, TIF, TGA, PCX, EMF и WMF) с заданными свойствами.

Сохранение в WMF формат не поддерживается. При сохранении в WMF формате файл записывается в формате EMF.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |