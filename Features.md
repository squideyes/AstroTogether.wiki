**AstroTogether** facilitates the creation and management of ad-hoc observing events:
  * Club-setup and management via a Blazor WASM site
    * An API for user import and management will be provided
    * Each club must have at least one "Club-Admin" user
    * Club-Admins may perform group CRUD, subject to policy
    * Site setup and management
  * All user interaction through a MAUI (Android + iPhone) app
    * The app will look similar to WhatsApp
    * Users self-register and then request to be part of one or more "crews"
      * Depending upon policy, crew-membership may be automatic or curated
    * Email address + password sign-in, via Azure AD B2C
      * Social sign-in via Facebook, Twitter, Google, too?!?
    * Site details, with maps, pictures and shared notes
      * A club-specific library of shared observing site info will be maintained 
  * Attendees of a given event share a single group chat
    * Crew members may create private channels amongst themselves
    * Event invites may be sent out via an email link
  * "I Will Attend" polls administered by event coordinators
  * Tecnical:
    * Android / iPhone app written in MAUI
    * Open-source 
    * Multi-tenant
    * Cloud functionality hosted in Azure
    * A simple SQL Server-hosted database
    * SignalR service 
    * Blob storage
    * Redis cache
    * Function app or Minimal API for web services
    * Blazor WASM app for administration
    * MAUI app distributed through Apple and Google Play stores


