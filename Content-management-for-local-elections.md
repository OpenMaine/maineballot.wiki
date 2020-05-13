For the November 2019 election, we added [local election ballot information](https://maineballot.org/local).

While state election ballot questions are managed as markdown files in the `_posts` directory (along with the `elections.yml` file in the `_data` directory), local elections content is driven by `csv` files in the `_data` directory (`local_elections` subdirectory) and markdown files in the `_local-elections` directory.

## Adding local elections
1. Create your local elections `csv` file using the headings `county,city,type,website,ballot,sorting county`
2. In `_pages`, you'll find a file called `local.md`. This file contains front matter for the _current_ election, and it references an `_include` that loops through your `csv` file and generates the local elections table. Except for `ballot`, the table headers are hard-coded in the include. You'll want to customize `ballot_description` in the front matter for the given election.
3. Make sure the `datafile` front matter key references the correct data file. The default name for the current election is `local.csv`, so the value in the front matter should be `datafile: local` (no extension).

## Archiving local elections
1. Create a markdown file for the local election you want to archive and add it to the `_local-archive` directory. This is a [Jekyll collection](https://jekyllrb.com/docs/collections/) that maps to the appropriate data files.
2. Create front matter for the archive markdown file. It should look like this:
```
---
layout: archive
title: "Local elections"
author_profile: false
datafile: local-2019-11
ballot_description: "What's on the November 2019 ballot"
election: November 2019 Election
---
```
Customize the front matter to the election details and the name of the respective data file.

3. Make sure the markdown file contains the include that will render the `csv` data. Add it to the markdown file in this format: `{% include local-election-data.html %}`

4. Be consistent in the way you name the files. The current convention for the markdown filename looks like this: `local-2019-11.md`. The current convention for data files looks like this: `local-2019-11.csv`.

When you add a local elections markdown file to the collection, it will automatically show up [in the elections archive](https://maineballot.org/archive/). This happens via the following markup in the `archive.html` in the root of the repository:

```
<h2>Local elections</h2>
  <ul>
    {% for local in site.local-archive reversed %}
        <li><a href="{{ local.url }}">{{ local.election }}</a>
        </li>
    {% endfor %}
  </ul>
```
This loops through the `_local-archive` collection and automatically outputs a list of the contents when Jekyll builds the site.

## Local election data file markup
The following code generates your local elections table from your `csv` file. It is located in the file `local-election-data.html` in the `_includes` directory.

Adding the include to a markdown file, with properly formatted front matter (see 👆) will render the data on the page.

The include also contains the markup that supports the in-page search.

```
<input id="town-search" type="text" placeholder="Search for town..." />

<table>
    <thead>
        <tr>
        <th>County</th>
        <th>City or town</th>
        <th>Election website</th>
        <th>{{ page.ballot_description }}</th>
        </tr>
    </thead>
    <tbody>  
    {% for local in site.data.local_elections[page.datafile] %}
      <tr>
        <td>{{ local.county }}</td>
        <td>{{ local.city }}</td>
        <td>
          {% if local.website %}
              <a href="{{ local.website }}">
                  {{ local.county }}{{ local.city }} {{ local.type }} website
              </a>
          {% endif %}
        </td>
        <td>{{ local.ballot }}</td>
      </tr>
    {% endfor %}
    </tbody>
</table>
```

