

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


| [API экспортных функций](export_function.md) > [Функции экспорта документов ](impex_fncts_common.md) ksSaveAsToRasterFormatW - Сохранить документ в растровом формате (Unicode) | Scroll [ [ [ ](kssaveastouncompressedrasterformat.md "К следующему разделу")](impex_fncts_common.md "На уровень выше")](kssaveastorasterformat.md "К предыдущему разделу") |
| --- | --- |
  
Аналог данной функции при использовании Automation - метод [ksDocument2D::SaveAsToRasterFormat](ksdocument2d_saveastorasterformat.md).

Синтаксис:

int LIB_FUNC ksSaveAsToRasterFormatW (reference sheet,

LPWSTR fileName,

RasterFormatParamW * par);

Входные параметры:

| sheet | \- указатель на документ, |
| --- | --- |
| fileName | \- полное имя файла документа, |
| par | \- [структура параметров записи в растровый формат](structrasterformatparamw.md). |
  
Возвращаемое значение:

| 1 | \- в случае удачного завершения, |
| --- | --- |
| 0 | \- в случае неудачи. |
  
Примечания:

1\. Метод позволяет сохранить присланный документ в растровом формате (BMP, GIF, JPG, PNG, TIF, TGA, PCX, EMF и WMF) с заданными свойствами. Cохранение в WMF формат не поддерживается. При сохранении в WMF формате файл записывается в формате EMF.

2\. Метод используется для чертежей, фрагментов, спецификаций, деталей и сборок.

3\. Для трехмерной модели предварительно нужно получить reference, используя функцию [ksGetReferenceFrom3dDocument](ksgetreferencefrom3ddocument.md) для COM или свойство [ksDocument3D::reference](ksdocument3d_reference.md) для Automation.

4\. Если параметр sheet=0, сохраняется текущий документ.

5\. При использовании ANSI следует использовать функцию [ksSaveAsToRasterFormat](kssaveastorasterformat.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |