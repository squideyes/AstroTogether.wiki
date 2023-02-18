**AstroTogether** facilitates the creation and management of ad-hoc observing events:


  * User interaction through and Android / iPhone app
  * Club-setup and management via an Admin Website


  * Open-source 
  * Multi-tenant
  * A user-import facility will be provided
  * An API for user maintenance will be provided
  * Each club must have at least one "Club-Admin" user
  * The app will look similar to WhatsApp
    * Club-Admins may perform group CRUD, subject to policy
  * Users may self-register and then request to be part of one or more groups
    * In all cases, participation is opt-in
    * Depending upon policy their group-membership may be automatic or curated
  * All user and group management will be via the app
  * Attendees of a given event share a single group chat
    * Group members may create private channels amongst themselves
  * Event signup will be handled via the app and/or an email link
    * Future users may opt into Twitter alerts, but this will require funding
  * Email address + password sign-in, via Azure AD B2C
    * Social sign-in via Facebook, Twitter, Google, too?!?
  * Site details, with mapping, pictures and shared notes, will facilitate gatherings
    * A club-specific library of shared observing site info will be maintained 
  * "I Will Attend" polls administered by event coordinators
* Tecnical:
  * App will be written in MAUI
  * Cloud functionality will be hosted in Azure
  * A simple SQL Server-hosted database
  * SignalR service 
  * Blob storage
  * Redis cache
  * Function app or Minimal API for web services
  * Blazor WASM app for administration
  * App distributed through Apple and Google Play stores


