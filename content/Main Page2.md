---
category: Main
subcategory: Dashboards, Index & ToDo
publish: true
---
# Table of Contents
```dataviewjs
const pages = dv.pages("")
    .where(p => p.category);

const categories = pages
    .map(p => p.category)
    .distinct()
    .sort();

for (const category of categories) {

    dv.header(2, category);

    const subs = pages
        .where(p => p.category === category)
        .map(p => p.subcategory)
        .distinct()
        .sort();

    for (const sub of subs) {

        dv.header(3, sub);

        const notes = pages
            .where(p =>
                p.category === category &&
                p.subcategory === sub
            )
            .sort(p => p.file.name, "asc");

        const details = dv.container.createEl("details");
        const summary = details.createEl("summary", {
            text: `Show ${notes.length} notes`
        });

        const list = details.createEl("ul");

        for (const note of notes) {
            const li = list.createEl("li");
            li.createEl("a", {
                text: note.file.name,
                cls: "internal-link",
                attr: {
                    "data-href": note.file.path,
                    href: note.file.path
                }
            });
        }
    }

    dv.el("hr", "");
}
```
