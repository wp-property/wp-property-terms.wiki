### What’s a term?

A term is a word, or a short phrase, used for **categorizing**, or grouping, similar listings. For example, "Swimming Pool", "Balcony" and "Private Garage" are examples of terms that can be used to describe general "features" of an apartment. Each term belongs to a particular [taxonomy](https://codex.wordpress.org/Taxonomies) - a fancy word for a grouping of terms.

Let's assume we are creating a site for cars. Cars have a variety of common taxonomies such as Make, Color, Transmission Type, etc. Each of those taxonomies will have its own set of terms - "BMW", "Audi", "Chevrolet", etc. are all examples of terms in the "Make" taxonomy while "blue", "red" and "azure" are examples of terms belonging to the "Color" taxonomy.

If we are creating a site for showcasing several apartment complexes, we want to allow our visitors to find apartments by certain amenities of a single apartment (e.g. something with a "balcony") as well as features that apply to **all apartments** at a particular complex (e.g. a "swimming pool" or "near downtown"). In this example we want to categorize the two terms into two separate taxonomies, "Features" and "Community Features".

### Why not use attributes?

Let's go back to the aforementioned car example. What if our site has several 3-Series BMWs and some Chevrolet Tahoes? We could create a separate attribute or taxonomy called "Models" but where would we associate models with makes? In technical words, we need a way to handle **parent and child relationships** between different terms. Since all Tahoes are Chevrolets the term "Tahoe" is a **child** of the term "Chevrolet", both terms belong to the same taxonomy, which we should call "Make & Model". If you're already familiar with WordPress, this is exactly how the "Category" taxonomy is used for organizing Posts, some categories have sub-categories. We use the same concept of "hierarchial terms" to organize listings.

### Screenshots


![wpp.terms.slide.screen3](https://storage.googleapis.com/media.usabilitydynamics.com/2015/06/b248814e-wpp.terms_.slide_.screen3.png)

![wpp.terms.slide.screen3](https://storage.googleapis.com/media.usabilitydynamics.com/2015/06/b248814e-wpp.terms_.slide_.screen3.png)

![wpp.terms.slide.screen2](https://storage.googleapis.com/media.usabilitydynamics.com/2015/06/6f98ae32-wpp.terms_.slide_.screen2.png)

![wpp.terms.slide.screen6](https://storage.googleapis.com/media.usabilitydynamics.com/2015/06/b5f191e3-wpp.terms_.slide_.screen6.png)

![wpp.terms.slide.screen5](https://storage.googleapis.com/media.usabilitydynamics.com/2015/06/dae4b04c-wpp.terms_.slide_.screen5.png)

![wpp.terms.slide.screen4](https://storage.googleapis.com/media.usabilitydynamics.com/2015/06/9a8a8da6-wpp.terms_.slide_.screen4.png)

### Search and Overview your Properties by Terms

You can [add taxonomy fields to your Property Search Widget](https://storage.googleapis.com/media.usabilitydynamics.com/2015/06/dae4b04c-wpp.terms_.slide_.screen5.png) or expand Property Search Shortcode:

`[property_search searchable_attributes="slug_of_your_taxonomy"]`

Do you want to show only properties which have specific term? It's easy! Just expand your Property Overview Shortcode:

`[property_overview slug_of_your_taxonomy="term"]`

![](https://storage.googleapis.com/media.usabilitydynamics.com/2015/06/2045d9fa-wpp.terms_.screen7.png)

### Cheat Sheet for [property_terms] Shortcode

</div>

</div>

</div>

<div data-index="8" id="panel-195281-3-0-1" class="so-panel widget widget_sow-editor panel-last-child">

<div class="so-widget-sow-editor so-widget-sow-editor-base">

<div class="siteorigin-widget-tinymce textwidget">

<table class="tablepress tablepress-id-21 table table-bordered table-striped" id="tablepress-21">

<thead>

<tr class="row-1 odd">

<th class="column-1">Parameter</th>

<th class="column-2">Type</th>

<th class="column-3">Default</th>

<th class="column-4">Description</th>

</tr>

</thead>

<tbody>

<tr class="row-2 even">

<td class="column-1">property_id</td>

<td class="column-2">number</td>

<td class="column-3">None. Meaning the shortcode will detect meta attribute from currently displayed property.</td>

<td class="column-4">If not empty, result will show particular term, which ID is set</td>

</tr>

<tr class="row-3 odd">

<td class="column-1">taxonomy</td>

<td class="column-2">csv</td>

<td class="column-3">None</td>

<td class="column-4">Renders Property terms of particular taxonomy</td>

</tr>

<tr class="row-4 even">

<td class="column-1">title</td>

<td class="column-2">boolen</td>

<td class="column-3">false</td>

<td class="column-4">Show title of chosen taxonomy</td>

</tr>

</tbody>

</table>

</div>

</div>

</div>

</div>

</div>

</div>


_Be aware! To prevent issues with property search, be sure your Taxonomies do not have similar slugs with Property Attributes' slugs._



Do you still not have this plugin?! It costs $0 for you! Just add it to cart now and you will have a great chance to see how it's easy to add our Add-ons and Themes on your site!

