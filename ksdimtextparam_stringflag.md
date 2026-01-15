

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


| [API интерфейсов. Версия 5](ag57940.md) > [Графический документ (Интерфейсы - ksDocument2D и IDocument2D) ](ksdocument2d.md) > [Интерфейсы параметров размеров ](cf1713887.md) > [Размерная надпись (Интерфейс ksDimTextParam) ](ksdimtextparam.md) > [ksDimTextParam - свойства ](ksdimtextparam_props.md) stringFlag - Тип используемого массива строк | Scroll [ [ [ ](ksdimtextparam_style.md "К следующему разделу")](ksdimtextparam_props.md "На уровень выше")](ksdimtextparam_sign.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksdimtextparam.md)

Тип данных:BOOL.

Значения свойства:

| FALSE | \- тип CHAR_STR_ARR - динамический массив строк символов, |
| --- | --- |
| TRUE | \- тип TEXT_LINE_ARR - динамический массив строк текста. |
  
Синтаксис Automation:

| stringFlag = iDimText.stringFlag | Получить свойство ([* ](1.md)) |
| --- | --- |
| iDimText.stringFlag = stringFlag | Установить свойство ([* ](1.md)) |
| stringFlag = iDimText.GetStringFlag() | Получить свойство ([**](2.md)) |
| iDimText.SetStringFlag( stringFlag ) | Установить свойство ([**](2.md)) |
  
Примечание:

Для функции [ksDocument2D::ksGetObjParam](ksdocument2d_ksgetobjparam.md) нужно определить свойство stringFlag.

Смотрите также:

– [ksDimTextParam::SetTextArr](ksdimtextparam_settextarr.md)

– [ksDimTextParam::GetTextArr](ksdimtextparam_gettextarr.md)

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |