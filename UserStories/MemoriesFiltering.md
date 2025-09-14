# Memories Filtering

## Backend
- [ ] Implement a backend http handler serving `POST` `/memories/search` requests accepting as a request body an object with set of filters and returns a `Request Wrapper` with list of `Memories`
    - [ ] Add filter by list of tag ids 

## Frontend
- [ ] Implement `Memory filters screen` - a screen showing list of possible filters and a search button
- [ ] Implement `Memory filter results screen` - a screen accepting filters object and renders list of memories fot it
- [ ] Search button on main memories list screen leading to the `Memory filters screen`
- [ ] Shortcut on tags screen - by clicking on tag need to open `Memory filter results screen` showing memories for given tag
