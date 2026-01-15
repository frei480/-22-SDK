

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


| [API интерфейсов. Версия 5](ag57940.md) > [Графический документ (Интерфейсы - ksDocument2D и IDocument2D) ](ksdocument2d.md) > [Интерфейсы параметров стилей объектов ](cf1711377.md) > [Стиль линии ](cf1753270.md) > [Стиль линии с “картинкой” (Интерфейс ksCurvePatternEx) ](kscurvepatternex.md) > [ksCurvePatternEx - свойства ](kscurvepatternex_props.md) pictureType - Тип картинки | Scroll [ [ [ ](kscurvepatternex_visibleseg.md "К следующему разделу")](kscurvepatternex_props.md "На уровень выше")](kscurvepatternex_invisibleseg.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](kscurvepatternex.md)

Тип данных:short.

Значения свойства:

| 0 | \- картинка в виде массивов ломаных линий (доступ к массиву с помощью методов [ksCurvePatternEx::GetCurvePicture](kscurvepatternex_getcurvepicture.md) и [ksCurvePatternEx::SetCurvePicture](kscurvepatternex_setcurvepicture.md)), |
| --- | --- |
| 1 | \- картинка в виде фрагмента (имя фрагмента-источника задается свойством [ksCurvePatternEx::frwName](kscurvepatternex_frwname.md)). |
  
Синтаксис Automation:

| pictureType = iCurvePatternEx.pictureType | Получить свойство ([* ](1.md)) |
| --- | --- |
| iCurvePatternEx.pictureType = pictureType | Установить свойство ([* ](1.md)) |
| pictureType = iCurvePatternEx.GetPictureType() | Получить свойство ([**](2.md)) |
| iCurvePatternEx.SetPictureType( pictureType ) | Установить свойство ([**](2.md)) |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |