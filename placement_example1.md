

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


| » Нет разделов более высокого уровня « Пример задания Placement детали | Scroll |
| --- | --- |
  
Последовательность установки направления осей задается абсолютными координатами направляющих векторов осей.

Для их задания нужно передавать сумму координат точки привязки и смещения.

// Получить указатель на интерфейс размещения детали

IPlacement *iPlacement = m_pPart->GetPlacement();

// Установить точку привязки:

iPlacement->SetOrigin(x, y, z);

// Установить направления осей:

iPlacement->SetAxis(

x 1,

y 0,

z 0,

0); // ось X

iPlacement->SetAxis(

x 0,

y 1,

z 0,

1); // ось Y

// Обновить Placement:

m_pPart->UpdatePlacement();

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |