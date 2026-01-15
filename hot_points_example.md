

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


| » Нет разделов более высокого уровня « Пример инсталляции шрифта хот-точек в Компас | Scroll |
| --- | --- |
  
class FontInstaller

{

HANDLE m_hFont = {};

public:

FontInstaller( HINSTANCE module, LPWSTR lpName );

~FontInstaller();

};

//------------------------------------------------------------------------------

///

// ---

FontInstaller::FontInstaller( HINSTANCE module, LPWSTR lpName )

{

PRECONDITION( module );

HRSRC hrc = ::FindResource( module, lpName, RT_RCDATA );

PRECONDITION( hrc );

DWORD dwrclen = ::SizeofResource( module, hrc );

PRECONDITION( dwrclen );

HGLOBAL hrcglobal = ::LoadResource( module, hrc );

PRECONDITION( hrcglobal );

void * pvrc = ::LockResource( hrcglobal );

PRECONDITION( pvrc );

DWORD fontsCount = 0;

m_hFont = ::AddFontMemResourceEx( pvrc, dwrclen, 0, &fontsCount );

PRECONDITION( m_hFont && fontsCount == 1 );

}

//------------------------------------------------------------------------------

///

// ---

FontInstaller::~FontInstaller()

{

::RemoveFontMemResourceEx( m_hFont );

}

////////////////////////////////////////////////////////////////////////////////

//

// Класс устанавливает хот-точечный шрифт.

//

////////////////////////////////////////////////////////////////////////////////

class HotPointsFontInstaller : public FontInstaller

{

public:

HotPointsFontInstaller()

: FontInstaller( module, MAKEINTRESOURCE( HOT_POINTS_FONT ) ){};

};

Библиотека по первому требованию должна зарегистрировать шрифт и разрегистрировать его при отключении библиотеки.

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |