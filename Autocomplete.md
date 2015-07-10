Na view:
    
    <div class="col-xs-4">
      <%= f.input :exame_pai, input_html: { data: { autocomplete_source: exames_path } } %>
    </div>

Em `assets/javascripts/autocomplete_custom.js`:

    $(function() {
      $('#exame_exame_pai').autocomplete({
        minLength: 2,
        source: $('#exame_exame_pai').data('autocomplete-source')
      });
    });

No controller:

    def index
      if params[:term] # autocomplete
        @exames = Exame.where('nome LIKE ?', "%#{ params[:term] }%").order(:nome)
      else
        ...
      end
    end



