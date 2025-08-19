# Extension Run Order

| # | Script                                 | Execution Phase   | Description                      |
|---|----------------------------------------|-------------------|----------------------------------|
| 10| `js/init.js`                           | document_start    | Extension initialization         |
| 20| `lib/jquery.min.js`                    | document_start    | jQuery library                   |
| 30| `utils.js`                             | document_start    | Utility functions                |
| 40| `js/themes.js`                         | document_start    | Theme management                 |
| 41| `themes/%theme_name%/style.css`        | ~                 | Theme styles                     |
| 42| `css/shkolo/blurData.css`              | ~                 | Blur personal information styles |
| 43| `css/shkolo/noAvatars.css`             | ~                 | Removes all avatars              |
| 44| `css/shkolo/rounded.css`               | ~                 | Rounds all ui elements           |
| 50| `shkolo.js`                            | document_end      | Main extension logic             |
| 60| `js/QoL.js`                            | document_end      | Quality of Life improvements     |
| 70| `js/add-ons/stats.js`                  | document_end      | Statistics add-on                |
| 80| `js/add-ons/dragable-sidebar.js`       | document_end      | Draggable sidebar functionality  |
| 90| `js/add-ons/resizable-sidebar.js`      | document_end      | Resizable sidebar functionality  |
|100| `js/widgets/__init__.js`               | document_end      | Widget system initialization     |
|110| `js/widgets/schedule.js`               | document_end      | Schedule widget                  |
|120| `js/widgets/control_tests.js`          | document_end      | Control tests widget             |
|130| `js/widgets/countdown.js`              | document_end      | Countdown widget                 |