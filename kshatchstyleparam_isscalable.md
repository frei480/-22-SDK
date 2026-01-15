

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


| [API интерфейсов. Версия 5](ag57940.md) > [Графический документ (Интерфейсы - ksDocument2D и IDocument2D) ](ksdocument2d.md) > [Интерфейсы параметров стилей объектов ](cf1711377.md) > [Стиль штриховки ](cf1754358.md) > [Стиль штриховки (Интерфейс ksHatchStyleParam) ](kshatchstyleparam.md) > [ksHatchStyleParam - свойства ](cf1712603.md) isScalable - Признак изменения расстояния между линиями штриховки | Scroll [ [ [ ](kshatchstyleparam_maychangeangle.md "К следующему разделу")](cf1712603.md "На уровень выше")](kshatchstyleparam_color.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](kshatchstyleparam.md)

Тип данных:short.

Значения свойства:

| 1 | \- по масштабу, |
| --- | --- |
| 0 | \- по шагу. |
  
Синтаксис Automation:

| isScalable = iHatchStyleParam.isScalable | Получить свойство ([* ](1.md)) |
| --- | --- |
| iHatchStyleParam.isScalable = isScalable | Установить свойство ([* ](1.md)) |
| isScalable = iHatchStyleParam.GetIsScalable() | Получить свойство ([**](2.md)) |
| iHatchStyleParam.SetIsScalable( isScalable ) | Установить свойство ([**](2.md)) |
  
Примечание:

Шаг используется, если штриховка состоит из сплошных линий (например, металл, неметалл). Масштаб используется, если штриховка состоит из прерывистых линий (например, жидкость); в этом случае изменяется не только расстояние между линиями, но и размер штрихов и расстояние между ними.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |