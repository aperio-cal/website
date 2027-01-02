---
title: "Todoist"
---

**Crate:** `adapter-todoist` · **Capabilities:** tasks

Todoist is a hosted task service. The adapter serves tasks only. One person can
be assigned to a task, and projects are shared by mail address.

It speaks Todoist's [API v1](https://developer.todoist.com/api/v1/). The older
REST v2 and Sync v9 are shut down (`410 Gone`). The adapter is built from the
documentation and tested against canned answers. It has not met a real account
yet.

## Authentication

A personal **API token** (Settings → Integrations → Developer), sent as a
`Bearer` token. It stands until it is revoked. The address is fixed:
`https://api.todoist.com/api/v1`.

`GET /user` names the token in its answer, so an answer that cannot be read is
never quoted in an error.

## Requests

- **Reading** goes through the REST paths, in pages of 200 (`results` and
  `next_cursor`; the completed tasks are called `items`). A row that moved to a
  later page meanwhile comes twice and counts once.
- **Projects and sections** are created, renamed and deleted through their REST
  paths.
- **Tasks and shares** are changed by commands of `POST /sync`
  (`commands.rs`). One request carries all commands of a save, in their order.
  They are no transaction: Todoist says of each what became of it
  (`sync_status`) and goes on behind one that failed.

Every command has a `uuid`, and a task that is made has the write operation's
key as its `uuid` and its `temp_id`. Todoist carries a `uuid` out once, so a
create that is sent again after a lost answer makes no second task.

## Data model mapping

- **Projects → task lists** (nested by `parent_id`). Archived ones are left
  out, and a frozen one (beyond what the user's plan allows) is read-only.
  Named colours become the hex values Todoist shows.
- **Sections** stand in the order of their `order_key`.
- **Status.** A task is done or not. In progress and cancelled stand as open.
- **Repeating tasks.** The rule is a sentence (`every other monday`). The task
  carries it as it is said (`UnreadRepeat::Said`), the editor shows it to read,
  and a new date is sent along with it. It is part of the date there, so a task
  whose day is taken away does not repeat any more. Checking such a
  task off moves it to its next date, as in Todoist, and the next read shows
  that.
- **Date.** `due.date` is a day, a day with a time that is the same everywhere,
  or an instant with a zone. An instant is read on this device's clock, and a
  task that has a zone keeps it. Aperio's own times are sent as the same
  everywhere.
- **Length.** `duration` in minutes is the end of a planned block. A length in
  days is left as it is and not shown.
- **Deadline.** A day.
- **Priority.** Todoist's 4 is the highest: 4 is high, 3 medium, 2 and 1 low.
  A task without a priority (1) keeps that until its priority is changed.
- **Assignee.** `responsible_uid`, one person. Of several the first is sent,
  with a warning. Names come from the project's collaborators, read only where
  somebody is assigned.
- **Everything else**, such as effort and Aperio's own repeat rules, stands in
  the managed block behind the description (`cal_core::extras`). Reminders and
  labels stay with each side.

**Completed tasks** are not among the tasks Todoist lists. Those of the last 30
days are read from `/tasks/completed/by_completion_date`. A turn of a repeating
task that was done does not count: the task itself goes on.

## Saving a task

A save reads the task first and compares. Only what differs is sent, so what
Aperio does not show stays as it is, and a save that changes nothing sends
nothing. `updated_at` is the task's version (its ETag): if Todoist holds another
one than the save was made from, it is a conflict and nothing is sent. Todoist
does not name the new version after a save, so until the next read there is
none to compare.

The commands of a save are `item_uncomplete`, `item_update`, `item_move` and
`item_close`, as needed and in this order.

Where one command failed and another one stood, the save is made in part
(`TodoistError::PartlySaved`), and it names its status as missing if that
failed. The copy of a moved task whose check-off failed comes back open and
names its status as left out.

## Collaboration

- **Who can be assigned:** `GET /projects/{id}/collaborators`. A 403 means the
  project cannot be shared, so nobody can. Every other failure is an error.
- **Who this is:** `GET /user`.
- **Shares:** `collaborators` and `collaborator_states` of `/sync`, where
  `invited` is an invitation that waits. `share_project` and
  `delete_collaborator` take the mail address. There are no rights to choose
  from.

## A busy server

HTTP 429 is a busy provider for the whole account, as an answer or as what
became of a command. It carries the wait Todoist names, the longer of its
`Retry-After` header and the body's `error_extra.retry_after`, in whole seconds
rounded up. A `retry_after` on any other error is no wait. A limit of the
user's plan (`MAX_ITEMS_LIMIT_REACHED`) is a refusal.

A failed command reads as its `http_code`, except that `…_NOT_FOUND` is always
a 404: Todoist says 400 there.

## Testing

`mockito`, with a small Todoist of its own (`fake.rs`) that carries out commands
and notes them. To be checked with a real account: the form of a date with a
time, a new date for a repeating task, and sharing.
