# Iteration 3 plan

## Iteration goal

## Feature

## Milestone

## Acceptance criteria

## Domain Model

![domain model](./img/domain_model.png)

With this model UserVote act as a medium between 2 models. Each record will associated to 1 user primary ey and 1 choice primary key. This model are able to count number of vote by filter UserVote with primary keys of choice then count number of record.

```python
def votes(choice: Choice) -> int:
        return UserVote.filter(choice = choice=choice.id).count()

```
