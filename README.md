# Project 5 - *Tumblr Feed*

Submitted by: **Wannie Zarwolo**

**Tumblr Feed** is an app that fetches photo posts from the Humans of New York Tumblr blog and shows them in a scrolling list, with each post's photo next to a short summary of its caption.

Time spent: **[X]** hours spent in total

## Required Features

The following **required** functionality is completed:

- [x] App displays a list of Tumblr blog posts in a scrolling list (table view)
- [x] Each post uses a custom table view cell with the post's photo and summary
- [x] Post data is fetched from the Tumblr API (Retrieve Published Posts endpoint)
- [x] Photos are loaded into the cells with the Nuke / NukeExtensions library

The following **optional** features are implemented:

- [ ] Fetch posts from a different blog
- [x] Pull to refresh the feed

The following **additional** features are implemented:

- [x] Rows size themselves to fit the summary (self-sizing cells with Auto Layout)
- [x] Rounded, aspect-fill photos that are cleared on cell reuse, so an old photo never flashes in a recycled row

## Video Walkthrough

[PASTE YOUR LOOM / GIF LINK HERE]

## Notes

- The table view needs its `dataSource` set and `reloadData()` called *after* the network request finishes. Otherwise the list stays empty because the posts arrive after the table first draws.
- Table view cells are reused while scrolling, so `PostCell.prepareForReuse()` clears the old image before the new photo loads.

## License

    Copyright 2026 Wannie Zarwolo

    Licensed under the Apache License, Version 2.0 (the "License");
    you may not use this file except in compliance with the License.
    You may obtain a copy of the License at

        http://www.apache.org/licenses/LICENSE-2.0

    Unless required by applicable law or agreed to in writing, software
    distributed under the License is distributed on an "AS IS" BASIS,
    WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
    See the License for the specific language governing permissions and
    limitations under the License.
