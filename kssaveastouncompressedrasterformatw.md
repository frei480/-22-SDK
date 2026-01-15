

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


| [API экспортных функций](export_function.md) > [Функции экспорта документов ](impex_fncts_common.md) ksSaveAsToUncompressedRasterFormatW - Сохранить документ в растровом формате без сжатия (Unicode) | Scroll [ [ [ ](cn1731963.md "К следующему разделу")](impex_fncts_common.md "На уровень выше")](kssaveastouncompressedrasterformat.md "К предыдущему разделу") |
| --- | --- |
  
Аналог данной функции при использовании Automation - метод [ksDocument2D::SaveAsToUncompressedRasterFormat](ksdocument2d_saveastouncompressedrasterformat.md).

Синтаксис:

int LIB_FUNC ksSaveAsToUncompressedRasterFormatW (reference pDoc,

char * fileName,

RasterFormatParamW * par);

Входные параметры:

| pDoc | \- указатель на документ, |
| --- | --- |
| fileName | \- имя файла документа, должно быть задано полное имя файла, |
| par | \- структура параметров для конвертации в растровый формат. |
  
Возвращаемое значение:

| 1 | \- в случае успешного завершения, |
| --- | --- |
| 0 | \- в случае неудачи. |
  
Примечание:

1\. Функция позволяет сохранить документ в растровом формате без сжатия, с заданными свойствами: цветом, форматом (BMP, GIF, JPG, PNG, TIF, TGA, PCX, EMF и WMF) и т.п. Подробнее см. описание [RasterFormatParamW](structrasterformatparamw.md).

охранение в WMF формат не поддерживается. При сохранении в WMF формате файл записывается в формате EMF.

2\. Функция используется для графических документов (чертеж, фрагмент), документов деталей и сборок, для спецификаций и текстовых документов. Для документов деталей и сборок предварительно нужно получить reference, используя функцию [ksGetReferenceFrom3dDocument](ksgetreferencefrom3ddocument.md) для COM или свойство [ksDocument3D::reference](ksdocument3d_reference.md) для Automation.

3\. При использовании ANSI следует использовать функцию [ksSaveAsToUncompressedRasterFormat](kssaveastouncompressedrasterformat.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |