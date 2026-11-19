## Shortcodes

***

### Button

> Displays a branded call to action button. [See some examples](http://uamsonlinedev.com/uams-button-examples/).

> Attributes:

> *   **color** : The color of the button. Options: **red**, **gray**, **blue**, or **green** (*Default: none*)
> *   **type**: Adjusts the image of the button. Options: **plus**, **go**, **external**, **play**, **pdf** (*Default: go*)
> *   **size**: Adjusts the size of the button. Options: **small**, **large** (*Default: None*)
> *   **url**: The URL where the button links to (*Default: None*)

> Examples:

      [button color=red url="http://uams.edu"]Button Text[/button]
      
      [button color="red" type=plus size="small" url="http://uams.edu"]Button Text[/button]

### Blogroll

> This is a shortcode that wraps the WordPress [get\_posts](https://codex.wordpress.org/Template_Tags/get_posts) function and templates out a blogroll. Any parameter you can pass to `get_posts` will be understood along with the following.

> Attributes:

> *   **excerpt** : Choose whether to show the excerpt in the blogroll. Options: **show**, **hide**. (*Default: hide*)
> *   **trim** : Whether or not to trim the words via WordPress [wp\_trim\_words](https://codex.wordpress.org/Function_Reference/wp_trim_words) function. Options: **true**, **false**. (*Default: false*)
> *   **image**:  Choose whether to show the featured image thumbnail. Options: **show**, **hide**. (*Default: hide*) *\[Ignored by card style]*
> *   **author**: Choose whether to show the author. Options: **show**, **hide**. (*Default: show*)
> *   **date**:  Choose whether to show the publish date. Options: **show**, **hide**. (*Default: show*)
> *   **titletag**:  The html element for the post titles. (*Default: h2*)
> *   **post\_type**:  The post type to look for.(*Default: post*)
> *   **number**:  The maximum number of results to return (*Default: 5*)
> *   \~~**mini**:  Use the miniture template instead of the default one. (*Default: false*)~~ ***depreciated, use style***
> *   **style**:  Use the template style. Options: **default**, **card**, **mini** (*Default: default*)
> *   **category**:  The WordPress category ID to limit the results from. (*Default: None*)
> *   **category\_name**:  The WordPress category name to limit the results from. (*Default: None*)

> Example:

      [blogroll number=3 trim=true style=card]

### iFrame

> Embed iframes into your post or page content without adjusting WordPress privileges.\
> The iframe url is tested against a list of allowed domains. If the domain is not in the list the iframe will not render.

> Attributes:

> *   **src** : The source URL of the embedded iframe (*Default: none*)
> *   **height** : The width of the embedded iframe (*Default: WordPress's embed size width setting*)
> *   **width** :  The height of the embedded iframe (*Default: WordPress's embed size height setting*)

> Example:

        [iframe src="https://www.youtube.com/embed/Bmb270rrRqQ" height="500" width="700"]

> Allowed domains:

        uams.edu,
        uamshealth.com,
        google.com,
        youtube.com,
        pgcalc.com,
        docs.google.com,
        vimeo.com,
        facebook.com,

### Intro

> This shortcode creates an italicized block of introduction text for the content.

> No attributes.

> Example:

      [intro] A block on introductory text for the content. [/intro]

### Map

> This shortcode embeds a map into the body content.

> Attributes:

> *   **building** : The building [id\_number](https://maps.uams.edu/map-ids/) (*Default: None*)
> *   **width** : The width of the embedded iframe (*Default: 100%*)
> *   **height** :  The height of the embedded iframe (*Default: 480px*)

> Example:

      [map building='135' width='100%' height='480'][/map]

### RSS

> This is a shortcode embeds an RSS blogroll into the body content. It behaves similarly to the UAMS RSS Widget.

> Attributes:

> *   **url** : The URL to parse for the RSS feed. (*Default: None*)
> *   **number**:  The maximum number of results to return (*Default: 5*)
> *   **title**:  The title for the RSS blogroll in the content (*Default: None*)
> *   **heading**:  The html element for the post titles. (*Default: h3*)
> *   **show\_image**:  Choose whether to show the RSS thumbnail. Options: **true**, **false**. (*Default: true*)
> *   **show\_date**:  Choose whether to show the publish date. Options: **true**, **false**. (*Default: true*)
> *   **show\_more**: Choose whether to show the author. Options: **true**, **false**. (*Default: true*)

> Example:

      [rss url="http://www.washington.edu/marketing/topic/wordpress/feed" number=3 title="Web Team Updates" heading="h2" show_image="false" show_date="false"]

### Tile box

> Display branded tiles to structure content in elegantly. [See an example of tiles here](http://#/).\
> Each tile is setup as a series of shortcodes wrapped in `[box]` shortcode.

> Attributes:

> *   **alignment** : How the text is aligned in each tile. Options: **centered** or **none** (*Default: none*)
> *   **color** : Background color of the tiles. Options: **tan** (*Default: none*)

> Example:

    [box alignment=centered]
        [tile] Text for tile one [/tile]
        [tile] Text for tile two [/tile]
        [tile] Text for tile three [/tile]
        [tile] Text for tile four [/tile]
      [/box]

### YouTube

> Embed a YouTube video or playlist into your post content.

> Attributes:

> *   **type** : Pick whether to display a single video or playlist. Options: **single**, **playlist**. (*Default: None*)
> *   **id** : The youtube video or playlist id  (*Default: None*)
> *   **max-results** (**OPTIONAL**):  The maximum number of results to return for a playlist (*Default: None*)

> Examples:

> **Single:**

      [youtube type='single' id='6sjcltWIlkQ']

> **Playlist:**

      [youtube type='playlist' id='PLgNkGpnjFWo9CN_HeVtujhMnUXK05iwgZ' max-results='10']

> **API key:** The shortcode's script asks the YouTube Data API for the video or playlist details, and the request needs an API key. The theme does not carry a key. Define it in the site's `wp-config.php`, above the line that says to stop editing:

      define( 'UAMS_YOUTUBE_API_KEY', 'the-key-from-google-cloud' );

> The theme passes the value to the browser as `uams_youtube.apiKey`, so it is a **browser key** that every visitor can read, and it has to be restricted in Google Cloud:
>
> *   **API restrictions:** allow only the YouTube Data API v3.
> *   **Application restrictions:** HTTP referrers, listing the site's domains.
>
> When the constant is not defined or is empty, the theme sends no request to YouTube and the shortcode's placeholder stays empty. To rotate the key, change the constant; no theme release is needed.

### Subpage List

> This shortcode lists out all the subpages relative to the current page.
> There are two views this shortcode can render: list or grid.
> The list view displays all the subpages as anchor tags in an HTML list element.
> The grid view displays all the subpages as boxes, with their title, excerpt and author if available.

> Attributes:

> *   **link** : The text in the anchor tag that will link to the subpage (*Default: Read more*)
> *   **tilebox** : Enable the grid layout of the subpages ( *Default: false* )

> Example:

     [subpage-list link="More information here" tilebox=true ]

### Accordion

> This is an accessible version of the accordion menu based off of Nicolas Hoffmann's [accessible jQuery accordion](http://a11y.nicolas-hoffmann.net/accordion/).

> Attributes:

> *   **active** : Open the accordion section by default (*Default: none*)
>
> Example:

      [accordion name='Accessible Accordion']
        [section title='Example'] Section[/section]
        [section title='Example' active='true'] Section[/section]
        [section title='Example'] Section[/section]
       [/accordion]

### Tabs

> This is an accessible version of the accordion menu based off of Nicolas Hoffmann's [Accessible tab panel using ARIA](https://van11y.net/accessible-tab-panel/)
> The title is what appears in each tab across the top. The link is optional.  The link is the text that is used in the hashtag (Ex. #linkname1). The Tab Text is the content for each tab.
>
> Example:

      [tabs name='Accessible Tabs']
        [tab title='Example'] Tab Text [/tab]
        [tab title='Example'] Tab Text [/tab]
        [tab title='Example'] Tab Text [/tab]
       [/tabs]

> Example with custom link names:

      [tabs name='Accessible Tabs']
        [tab title='Example' link='linkname1'] Tab Text [/tab]
        [tab title='Example' link='linkname2'] Tab Text [/tab]
        [tab title='Example' link='linkname3'] Tab Text [/tab]
       [/tabs]

<!-- ### Custom Menu ###
> This shortcode pulls in a custom menu that can be created under _Dashboard > Appearance > Menus_. Icons can be added in the class field in the menu builder. View the [full set of icons](http://www.#.edu/brand/web-2/html-web-components/web-icons/) for more information.
> 
> Example:   
```
  [custommenu menu=Menu-name-here]
```
> Attributes:  

> -  __menu__ : Enter the name of the menu found in _Dashboard > Appearance > Menus_. (_Default: Main menu_)   --> 
