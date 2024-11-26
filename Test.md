package br.concurso.com.brothers;

import android.annotation.SuppressLint;
import android.app.Dialog;
import android.content.Intent;
import android.graphics.Color;
import android.os.Build;
import android.os.Bundle;
import android.os.Handler;

import androidx.appcompat.app.AppCompatActivity;

import android.os.Parcelable;
import android.text.Html;
import android.view.Menu;
import android.view.MenuItem;
import android.view.View;
import android.view.ViewGroup;
import android.widget.Button;
import android.widget.EditText;
import android.widget.ImageView;
import android.widget.LinearLayout;
import android.widget.TextView;
import android.widget.Toast;

import com.google.firebase.auth.FirebaseAuth;
import com.google.firebase.auth.FirebaseUser;
import com.google.firebase.database.DataSnapshot;
import com.google.firebase.database.DatabaseError;
import com.google.firebase.database.DatabaseReference;
import com.google.firebase.database.FirebaseDatabase;
import com.google.firebase.database.Query;
import com.google.firebase.database.ValueEventListener;
import com.squareup.picasso.Picasso;

import org.w3c.dom.Comment;

import java.io.Serializable;
import java.text.SimpleDateFormat;
import java.util.ArrayList;
import java.util.Collections;
import java.util.Date;
import java.util.HashMap;
import java.util.List;
import java.util.Locale;
import java.util.Map;
import java.util.Random;

import model.Question;


public class QuestaoSimulado extends AppCompatActivity {
    private Question currentQuestion;
    Button b1, b2, b3, b4, bt, sendButton;
    TextView t1_question, timerTxt, title1, acertos, acertos2, resolucao, url, banca, ano, prova, disciplina;
    ImageView img;
    private String Rightanswer, Professor;
    private TextView commentsTextViewDialog;
    private DatabaseReference reference, databaseRef;
    private ValueEventListener valueEventListener;
    long maxid = 0;
    private List<Question> questions;
    private List<Question> questionsDisplayed = new ArrayList<>();

    private int quizCount = 1;

    private int randomIndex;
    int position = 1;
    private int count = 1;
    int correct = 0;
    int wrong = 0;
    //Legislacao
    int correctLeg = 0;
    int wrongLeg = 0;
    private FirebaseAuth mAuth;
    private DatabaseReference usersRef;



    @SuppressLint("MissingInflatedId")
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.layout_brothers);//activity_questoresgalera
        overridePendingTransition(R.anim.entrando, R.anim.saindo);

        questions = new ArrayList<>();
        //////
        List<Question> allQuestions = new ArrayList<>();
        List<Question> portuguesQuestions = new ArrayList<>();
        List<Question> criminologiaQuestions = new ArrayList<>();


        if (getIntent().hasExtra("QUESTAO_ATUAL")) {
            currentQuestion = getIntent().getParcelableExtra("QUESTAO_ATUAL");
            // Preencha os elementos do layout com os detalhes da questão atual
        }

        banca = (TextView) findViewById(R.id.banca);
        ano = (TextView) findViewById(R.id.ano);
        prova = (TextView) findViewById(R.id.prova);
        disciplina = (TextView) findViewById(R.id.disciplina);

        img  = (ImageView)findViewById(R.id.image);
        url = (TextView) findViewById(R.id.text);
        sendButton = (Button) findViewById(R.id.sendButton);
        bt = (Button) findViewById(R.id.btproxima);
        b1 = (Button) findViewById(R.id.buton1);
        b2 = (Button) findViewById(R.id.buton2);
        b3 = (Button) findViewById(R.id.buton3);
        b4 = (Button) findViewById(R.id.buton4);
        t1_question = (TextView) findViewById(R.id.questionsTxt);

        resolucao = (TextView)findViewById(R.id.resolucao);
        resolucao.setVisibility(View.INVISIBLE);
        bt.setVisibility(View.INVISIBLE);





// Faça a consulta para ordenar as questões pela disciplina "Legislação"

// Carrega questões de Criminologia (limite 5)
        DatabaseReference criminologiaRef = FirebaseDatabase.getInstance().getReference("SIMULADOS").child("Simulado1").child("Criminologia");
        criminologiaRef.limitToFirst(5).addListenerForSingleValueEvent(new ValueEventListener() {
            @Override
            public void onDataChange(@NonNull DataSnapshot snapshot) {
                for (DataSnapshot dss : snapshot.getChildren()) {
                    Question question = dss.getValue(Question.class);
                    Collections.shuffle(criminologiaQuestions);
                    criminologiaQuestions.add(question); // Adiciona questões de criminologia
                }

                // Após carregar todas as questões de criminologia, continue para carregar as de português
                carregarPortuguesQuestions();
            }

            private void carregarPortuguesQuestions() {
                DatabaseReference portuguesRef = FirebaseDatabase.getInstance().getReference("SIMULADOS").child("Simulado1").child("portugues");
                portuguesRef.limitToFirst(5).addListenerForSingleValueEvent(new ValueEventListener() {
                    @Override
                    public void onDataChange(@NonNull DataSnapshot snapshot) {
                        for (DataSnapshot dss : snapshot.getChildren()) {
                            Question question = dss.getValue(Question.class);
                            Collections.shuffle(portuguesQuestions);
                            portuguesQuestions.add(question); // Adiciona questões de português
                        }

                        // Depois de carregar tudo, junte as listas e finalize
                        finalizarQuestões();
                    }

                    private void finalizarQuestões() {
                        List<Question> allQuestions = new ArrayList<>();
                        allQuestions.addAll(criminologiaQuestions); // Primeiro as questões de criminologia
                        allQuestions.addAll(portuguesQuestions); // Depois as questões de português

                        // Agora, as questões de criminologia virão primeiro, seguidas das de português
                        questions.addAll(allQuestions);
                    }

                    @Override
                    public void onCancelled(@NonNull DatabaseError error) {}
                });
            }

            @Override
            public void onCancelled(@NonNull DatabaseError error) {}
        });

// Função para carregar as questões de Português


// Função para juntar as questões e exibir




        reference = FirebaseDatabase.getInstance().getReference("SIMULADOS").child("Simulado1");
        valueEventListener = new ValueEventListener() {
            @Override
            public void onDataChange(DataSnapshot dataSnapshot) {
                count = (int) dataSnapshot.getChildrenCount();
                questions = new ArrayList<>();

                // Adiciona as questões das disciplinas
                questions.addAll(portuguesQuestions);
                questions.addAll(criminologiaQuestions);


                // Embaralha as questões


                if (!questions.isEmpty()) {
                    currentQuestion = questions.get(0);
                    updateQuestion();
                }
            }

            @Override
            public void onCancelled(DatabaseError databaseError) {
                // Trata o erro
            }
        };


    }

    private void updateQuestion() {



        if (questions == null || questions.isEmpty()) {
            // Exibe uma mensagem ou faz alguma outra ação caso não haja questões disponíveis
            return;
        }

        // Verifica se todas as questões foram exibidas
        if (questionsDisplayed.size() == questions.size()) {
            // Exibe uma mensagem ou faz alguma outra ação caso todas as questões já tenham sido exibidas
            Intent intent = new Intent(getApplicationContext(), simulado5Resultcaveira.class);
            intent.putExtra("COUNT", count);
            intent.putExtra("COUNTLEG", correctLeg);
            intent.putExtra("COUNTLEGwrong", wrongLeg);
            intent.putExtra("RIGHT_ANSWER_COUNT", correct);

            Map<String, Integer> quantidadeQuestoesPorDisciplina = new HashMap<>();
            for (Question question : questionsDisplayed) {
                String disciplina = question.getDisciplina();

                if (quantidadeQuestoesPorDisciplina.containsKey(disciplina)) {
                    int quantidadeAtual = quantidadeQuestoesPorDisciplina.get(disciplina);
                    quantidadeQuestoesPorDisciplina.put(disciplina, quantidadeAtual + 1);
                } else {
                    quantidadeQuestoesPorDisciplina.put(disciplina, 1);
                }
            }

            intent.putExtra("QUANTIDADE_QUESTOES_DISCIPLINA", (Serializable) quantidadeQuestoesPorDisciplina);



            startActivity(intent);
            finish();
            overridePendingTransition(R.anim.entrando, R.anim.saindo);
            return;
        }

        // Obtém um índice aleatório que ainda não foi exibido
        // Verifica se ainda existem questões para exibir
        if (randomIndex < questions.size()) {
            // A questão atual é a próxima na lista (sem aleatoriedade)
            Question currentQuestion = questions.get(randomIndex);

            // Armazena a questão exibida
            questionsDisplayed.add(currentQuestion);

            // Incrementa o índice para a próxima questão
            randomIndex++;
        }

        // Armazena a questão exibida na lista de questões já exibidas


        this.setTitle((position) + " de " + questions.size());

        if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.N) {
            t1_question.setText(Html.fromHtml( questions.get(randomIndex).getQuestion(), Html.FROM_HTML_MODE_COMPACT));
        }



        // Exibe a questão e as opções de resposta
        Picasso.get()

                .load(questions.get(randomIndex).getUrl())
                .resize(0, 640)
                .into(img);


        banca.setText(questions.get(randomIndex).getBanca());
        ano.setText(questions.get(randomIndex).getAno());
        prova.setText(questions.get(randomIndex).getProva());
        disciplina.setText(questions.get(randomIndex).getDisciplina());


        Rightanswer = questions.get(randomIndex).getAnswer();
        resolucao.setText(questions.get(randomIndex).getResolucao());

        List<String> options = new ArrayList<>();
        options.add(questions.get(randomIndex).getOption1());
        options.add(questions.get(randomIndex).getOption2());
        options.add(questions.get(randomIndex).getOption3());
        options.add(questions.get(randomIndex).getOption4());

        Collections.shuffle(options);


        b1.setText(options.get(0));
        b2.setText(options.get(1));
        b3.setText(options.get(2));
        b4.setText(options.get(3));

// Exibir comentários, se houver


        b1.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View view) {
                if (b1.getText().toString().equals(Rightanswer)) {
                    b1.setBackgroundColor(Color.GREEN);

                    mAuth = FirebaseAuth.getInstance();
                    usersRef = FirebaseDatabase.getInstance().getReference("users");

                    FirebaseUser currentUser = mAuth.getCurrentUser();
                    if (currentUser != null) {
                        String userId = currentUser.getUid();
                        String disciplinaNome = questions.get(randomIndex).getDisciplina();
                        DatabaseReference disciplinaRef = usersRef.child(userId).child("disciplinas").child(disciplinaNome);
                        disciplinaRef.addListenerForSingleValueEvent(new ValueEventListener() {
                            @Override
                            public void onDataChange(@NonNull DataSnapshot dataSnapshot) {
                                if (dataSnapshot.exists()) {
                                    DisciplinaInfo disciplinaInfo = dataSnapshot.getValue(DisciplinaInfo.class);
                                    if (disciplinaInfo != null) {
                                        int acertos = disciplinaInfo.getAcertos() + 1;
                                        int resolvidas = disciplinaInfo.getResolvidas() + 1;
                                        disciplinaRef.child("acertos").setValue(acertos);
                                        disciplinaRef.child("resolvidas").setValue(resolvidas);
                                    }
                                }
                            }


                            @Override
                            public void onCancelled(@NonNull DatabaseError databaseError) {
                                // Ocorreu um erro ao acessar o banco de dados
                            }
                        });
                    }
                    correct++;
                    b1.setEnabled(false);
                    b2.setEnabled(false);
                    b3.setEnabled(false);
                    b4.setEnabled(false);
                    bt.setVisibility(View.VISIBLE);
                    resolucao.setVisibility(View.VISIBLE);


                    bt.setOnClickListener(new View.OnClickListener() {
                        @Override
                        public void onClick(View view) {
                            Handler handler = new Handler();
                            handler.postDelayed(new Runnable() {
                                @Override
                                public void run() {

                                    b1.setBackgroundColor(Color.parseColor("#444444"));
                                    b1.setEnabled(true);
                                    b2.setEnabled(true);
                                    b3.setEnabled(true);
                                    b4.setEnabled(true);
                                    resolucao.setVisibility(View.INVISIBLE);
                                    bt.setVisibility(View.INVISIBLE);


                                    if (questionsDisplayed.size() == questions.size()) {
                                        //Show
                                        Intent intent = new Intent(getApplicationContext(), simulado5Resultcaveira.class);
                                        intent.putExtra("COUNT", count);
                                        intent.putExtra("RIGHT_ANSWER_COUNT", correct);
                                        Map<String, Integer> quantidadeQuestoesPorDisciplina = new HashMap<>();
                                        for (Question question : questionsDisplayed) {
                                            String disciplina = question.getDisciplina();

                                            if (quantidadeQuestoesPorDisciplina.containsKey(disciplina)) {
                                                int quantidadeAtual = quantidadeQuestoesPorDisciplina.get(disciplina);
                                                quantidadeQuestoesPorDisciplina.put(disciplina, quantidadeAtual + 1);
                                            } else {
                                                quantidadeQuestoesPorDisciplina.put(disciplina, 1);
                                            }
                                        }

                                        intent.putExtra("QUANTIDADE_QUESTOES_DISCIPLINA", (Serializable) quantidadeQuestoesPorDisciplina);

                                        startActivity(intent);
                                        finish();
                                        overridePendingTransition(R.anim.entrando, R.anim.saindo);

                                    } else {
                                        quizCount++;
                                        position++;
                                        updateQuestion();
                                    }



                                }
                            }, 0);
                        }
                    });



                } else {
                    mAuth = FirebaseAuth.getInstance();
                    usersRef = FirebaseDatabase.getInstance().getReference("users");

                    FirebaseUser currentUser = mAuth.getCurrentUser();
                    if (currentUser != null) {
                        String userId = currentUser.getUid();
                        String disciplinaNome = questions.get(randomIndex).getDisciplina();
                        DatabaseReference disciplinaRef = usersRef.child(userId).child("disciplinas").child(disciplinaNome);
                        disciplinaRef.addListenerForSingleValueEvent(new ValueEventListener() {
                            @Override
                            public void onDataChange(@NonNull DataSnapshot dataSnapshot) {
                                if (dataSnapshot.exists()) {
                                    DisciplinaInfo disciplinaInfo = dataSnapshot.getValue(DisciplinaInfo.class);
                                    if (disciplinaInfo != null) {
                                        int erros = disciplinaInfo.getErros() + 1;
                                        int resolvidas = disciplinaInfo.getResolvidas() + 1;
                                        disciplinaRef.child("erros").setValue(erros);
                                        disciplinaRef.child("resolvidas").setValue(resolvidas);
                                    }
                                }
                            }


                            @Override
                            public void onCancelled(@NonNull DatabaseError databaseError) {
                                // Ocorreu um erro ao acessar o banco de dados
                            }
                        });
                    }
                    // answer is wrong..
                    wrong++;
                    b1.setBackgroundColor(Color.RED);

                    if (b2.getText().toString().equals(Rightanswer)) {
                        b2.setBackgroundColor(Color.GREEN);
                        b1.setEnabled(false);
                        b2.setEnabled(false);
                        b3.setEnabled(false);
                        b4.setEnabled(false);
                        resolucao.setVisibility(View.VISIBLE);
                        bt.setVisibility(View.VISIBLE);
                    } else if (b3.getText().toString().equals(Rightanswer)) {
                        b3.setBackgroundColor(Color.GREEN);
                        b1.setEnabled(false);
                        b2.setEnabled(false);
                        b3.setEnabled(false);
                        b4.setEnabled(false);
                        bt.setVisibility(View.VISIBLE);
                        resolucao.setVisibility(View.VISIBLE);
                    } else if (b4.getText().toString().equals(Rightanswer)) {
                        b4.setBackgroundColor(Color.GREEN);
                        b1.setEnabled(false);
                        b2.setEnabled(false);
                        b3.setEnabled(false);
                        b4.setEnabled(false);
                        bt.setVisibility(View.VISIBLE);
                        resolucao.setVisibility(View.VISIBLE);

                    }

                    bt.setOnClickListener(new View.OnClickListener() {
                        @Override
                        public void onClick(View view) {
                            Handler handler = new Handler();
                            handler.postDelayed(new Runnable() {
                                @Override
                                public void run() {

                                    b1.setBackgroundColor(Color.parseColor("#444444"));
                                    b2.setBackgroundColor(Color.parseColor("#444444"));
                                    b3.setBackgroundColor(Color.parseColor("#444444"));
                                    b4.setBackgroundColor(Color.parseColor("#444444"));
                                    b1.setEnabled(true);
                                    b2.setEnabled(true);
                                    b3.setEnabled(true);
                                    b4.setEnabled(true);
                                    resolucao.setVisibility(View.INVISIBLE);
                                    bt.setVisibility(View.INVISIBLE);

                                    overridePendingTransition(R.anim.entrando, R.anim.saindo);

                                    if (questionsDisplayed.size() == questions.size()) {
                                        //Show
                                        Intent intent = new Intent(getApplicationContext(), simulado5Resultcaveira.class);
                                        intent.putExtra("COUNT", count);
                                        intent.putExtra("RIGHT_ANSWER_COUNT", correct);
                                        Map<String, Integer> quantidadeQuestoesPorDisciplina = new HashMap<>();
                                        for (Question question : questionsDisplayed) {
                                            String disciplina = question.getDisciplina();

                                            if (quantidadeQuestoesPorDisciplina.containsKey(disciplina)) {
                                                int quantidadeAtual = quantidadeQuestoesPorDisciplina.get(disciplina);
                                                quantidadeQuestoesPorDisciplina.put(disciplina, quantidadeAtual + 1);
                                            } else {
                                                quantidadeQuestoesPorDisciplina.put(disciplina, 1);
                                            }
                                        }

                                        intent.putExtra("QUANTIDADE_QUESTOES_DISCIPLINA", (Serializable) quantidadeQuestoesPorDisciplina);

                                        startActivity(intent);
                                        finish();
                                        overridePendingTransition(R.anim.entrando, R.anim.saindo);

                                    }  else {
                                        quizCount++;
                                        position++;
                                        updateQuestion();
                                    }


                                }
                            }, 0);
                        }
                    });


                }

            }
        });
        b2.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View view) {
                if (b2.getText().toString().equals(Rightanswer)) {
                    b2.setBackgroundColor(Color.GREEN);

                    mAuth = FirebaseAuth.getInstance();
                    usersRef = FirebaseDatabase.getInstance().getReference("users");

                    FirebaseUser currentUser = mAuth.getCurrentUser();
                    if (currentUser != null) {
                        String userId = currentUser.getUid();
                        String disciplinaNome = questions.get(randomIndex).getDisciplina();
                        DatabaseReference disciplinaRef = usersRef.child(userId).child("disciplinas").child(disciplinaNome);
                        disciplinaRef.addListenerForSingleValueEvent(new ValueEventListener() {
                            @Override
                            public void onDataChange(@NonNull DataSnapshot dataSnapshot) {
                                if (dataSnapshot.exists()) {
                                    DisciplinaInfo disciplinaInfo = dataSnapshot.getValue(DisciplinaInfo.class);
                                    if (disciplinaInfo != null) {
                                        int acertos = disciplinaInfo.getAcertos() + 1;
                                        int resolvidas = disciplinaInfo.getResolvidas() + 1;
                                        disciplinaRef.child("acertos").setValue(acertos);
                                        disciplinaRef.child("resolvidas").setValue(resolvidas);
                                    }
                                }
                            }


                            @Override
                            public void onCancelled(@NonNull DatabaseError databaseError) {
                                // Ocorreu um erro ao acessar o banco de dados
                            }
                        });
                    }
                    correct++;
                    b1.setEnabled(false);
                    b2.setEnabled(false);
                    b3.setEnabled(false);
                    b4.setEnabled(false);
                    bt.setVisibility(View.VISIBLE);
                    resolucao.setVisibility(View.VISIBLE);


                    bt.setOnClickListener(new View.OnClickListener() {
                        @Override
                        public void onClick(View view) {
                            Handler handler = new Handler();
                            handler.postDelayed(new Runnable() {
                                @Override
                                public void run() {

                                    b2.setBackgroundColor(Color.parseColor("#444444"));
                                    b1.setEnabled(true);
                                    b2.setEnabled(true);
                                    b3.setEnabled(true);
                                    b4.setEnabled(true);
                                    resolucao.setVisibility(View.INVISIBLE);
                                    bt.setVisibility(View.INVISIBLE);

                                    overridePendingTransition(R.anim.entrando, R.anim.saindo);

                                    if (questionsDisplayed.size() == questions.size()) {
                                        //Show
                                        Intent intent = new Intent(getApplicationContext(), simulado5Resultcaveira.class);
                                        intent.putExtra("COUNT", count);
                                        intent.putExtra("RIGHT_ANSWER_COUNT", correct);
                                        Map<String, Integer> quantidadeQuestoesPorDisciplina = new HashMap<>();
                                        for (Question question : questionsDisplayed) {
                                            String disciplina = question.getDisciplina();

                                            if (quantidadeQuestoesPorDisciplina.containsKey(disciplina)) {
                                                int quantidadeAtual = quantidadeQuestoesPorDisciplina.get(disciplina);
                                                quantidadeQuestoesPorDisciplina.put(disciplina, quantidadeAtual + 1);
                                            } else {
                                                quantidadeQuestoesPorDisciplina.put(disciplina, 1);
                                            }
                                        }

                                        intent.putExtra("QUANTIDADE_QUESTOES_DISCIPLINA", (Serializable) quantidadeQuestoesPorDisciplina);

                                        startActivity(intent);
                                        finish();
                                        overridePendingTransition(R.anim.entrando, R.anim.saindo);

                                    } else {
                                        quizCount++;
                                        position++;
                                        updateQuestion();
                                    }

                                }
                            }, 0);
                        }
                    });



                } else {
                    mAuth = FirebaseAuth.getInstance();
                    usersRef = FirebaseDatabase.getInstance().getReference("users");

                    FirebaseUser currentUser = mAuth.getCurrentUser();
                    if (currentUser != null) {
                        String userId = currentUser.getUid();
                        String disciplinaNome = questions.get(randomIndex).getDisciplina();
                        DatabaseReference disciplinaRef = usersRef.child(userId).child("disciplinas").child(disciplinaNome);
                        disciplinaRef.addListenerForSingleValueEvent(new ValueEventListener() {
                            @Override
                            public void onDataChange(@NonNull DataSnapshot dataSnapshot) {
                                if (dataSnapshot.exists()) {
                                    DisciplinaInfo disciplinaInfo = dataSnapshot.getValue(DisciplinaInfo.class);
                                    if (disciplinaInfo != null) {
                                        int erros = disciplinaInfo.getErros() + 1;
                                        int resolvidas = disciplinaInfo.getResolvidas() + 1;
                                        disciplinaRef.child("erros").setValue(erros);
                                        disciplinaRef.child("resolvidas").setValue(resolvidas);
                                    }
                                }
                            }


                            @Override
                            public void onCancelled(@NonNull DatabaseError databaseError) {
                                // Ocorreu um erro ao acessar o banco de dados
                            }
                        });
                    }
                    // answer is wrong..
                    wrong++;
                    b2.setBackgroundColor(Color.RED);

                    if (b1.getText().toString().equals(Rightanswer)) {
                        b1.setBackgroundColor(Color.GREEN);
                        b1.setEnabled(false);
                        b2.setEnabled(false);
                        b3.setEnabled(false);
                        b4.setEnabled(false);
                        resolucao.setVisibility(View.VISIBLE);
                        bt.setVisibility(View.VISIBLE);
                    } else if (b3.getText().toString().equals(Rightanswer)) {
                        b3.setBackgroundColor(Color.GREEN);
                        b1.setEnabled(false);
                        b2.setEnabled(false);
                        b3.setEnabled(false);
                        b4.setEnabled(false);
                        bt.setVisibility(View.VISIBLE);
                        resolucao.setVisibility(View.VISIBLE);
                    } else if (b4.getText().toString().equals(Rightanswer)) {
                        b4.setBackgroundColor(Color.GREEN);
                        b1.setEnabled(false);
                        b2.setEnabled(false);
                        b3.setEnabled(false);
                        b4.setEnabled(false);
                        bt.setVisibility(View.VISIBLE);
                        resolucao.setVisibility(View.VISIBLE);

                    }

                    bt.setOnClickListener(new View.OnClickListener() {
                        @Override
                        public void onClick(View view) {
                            Handler handler = new Handler();
                            handler.postDelayed(new Runnable() {
                                @Override
                                public void run() {

                                    b1.setBackgroundColor(Color.parseColor("#444444"));
                                    b2.setBackgroundColor(Color.parseColor("#444444"));
                                    b3.setBackgroundColor(Color.parseColor("#444444"));
                                    b4.setBackgroundColor(Color.parseColor("#444444"));
                                    b1.setEnabled(true);
                                    b2.setEnabled(true);
                                    b3.setEnabled(true);
                                    b4.setEnabled(true);
                                    resolucao.setVisibility(View.INVISIBLE);
                                    bt.setVisibility(View.INVISIBLE);

                                    overridePendingTransition(R.anim.entrando, R.anim.saindo);
                                    if (questionsDisplayed.size() == questions.size()) {
                                        //Show
                                        Intent intent = new Intent(getApplicationContext(), simulado5Resultcaveira.class);
                                        intent.putExtra("COUNT", count);
                                        intent.putExtra("RIGHT_ANSWER_COUNT", correct);
                                        Map<String, Integer> quantidadeQuestoesPorDisciplina = new HashMap<>();
                                        for (Question question : questionsDisplayed) {
                                            String disciplina = question.getDisciplina();

                                            if (quantidadeQuestoesPorDisciplina.containsKey(disciplina)) {
                                                int quantidadeAtual = quantidadeQuestoesPorDisciplina.get(disciplina);
                                                quantidadeQuestoesPorDisciplina.put(disciplina, quantidadeAtual + 1);
                                            } else {
                                                quantidadeQuestoesPorDisciplina.put(disciplina, 1);
                                            }
                                        }

                                        intent.putExtra("QUANTIDADE_QUESTOES_DISCIPLINA", (Serializable) quantidadeQuestoesPorDisciplina);

                                        startActivity(intent);
                                        finish();
                                        overridePendingTransition(R.anim.entrando, R.anim.saindo);

                                    }  else {
                                        quizCount++;
                                        position++;
                                        updateQuestion();
                                    }

                                }
                            }, 0);
                        }
                    });


                }

            }
        });

        b3.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View view) {
                if (b3.getText().toString().equals(Rightanswer)) {
                    b3.setBackgroundColor(Color.GREEN);
                    mAuth = FirebaseAuth.getInstance();
                    usersRef = FirebaseDatabase.getInstance().getReference("users");

                    FirebaseUser currentUser = mAuth.getCurrentUser();
                    if (currentUser != null) {
                        String userId = currentUser.getUid();
                        String disciplinaNome = questions.get(randomIndex).getDisciplina();
                        DatabaseReference disciplinaRef = usersRef.child(userId).child("disciplinas").child(disciplinaNome);
                        disciplinaRef.addListenerForSingleValueEvent(new ValueEventListener() {
                            @Override
                            public void onDataChange(@NonNull DataSnapshot dataSnapshot) {
                                if (dataSnapshot.exists()) {
                                    DisciplinaInfo disciplinaInfo = dataSnapshot.getValue(DisciplinaInfo.class);
                                    if (disciplinaInfo != null) {
                                        int acertos = disciplinaInfo.getAcertos() + 1;
                                        int resolvidas = disciplinaInfo.getResolvidas() + 1;
                                        disciplinaRef.child("acertos").setValue(acertos);
                                        disciplinaRef.child("resolvidas").setValue(resolvidas);
                                    }
                                }
                            }


                            @Override
                            public void onCancelled(@NonNull DatabaseError databaseError) {
                                // Ocorreu um erro ao acessar o banco de dados
                            }
                        });
                    }
                    correct++;
                    b1.setEnabled(false);
                    b2.setEnabled(false);
                    b3.setEnabled(false);
                    b4.setEnabled(false);
                    bt.setVisibility(View.VISIBLE);
                    resolucao.setVisibility(View.VISIBLE);


                    bt.setOnClickListener(new View.OnClickListener() {
                        @Override
                        public void onClick(View view) {
                            Handler handler = new Handler();
                            handler.postDelayed(new Runnable() {
                                @Override
                                public void run() {

                                    b3.setBackgroundColor(Color.parseColor("#444444"));
                                    b1.setEnabled(true);
                                    b2.setEnabled(true);
                                    b3.setEnabled(true);
                                    b4.setEnabled(true);
                                    resolucao.setVisibility(View.INVISIBLE);
                                    bt.setVisibility(View.INVISIBLE);

                                    overridePendingTransition(R.anim.entrando, R.anim.saindo);

                                    if (questionsDisplayed.size() == questions.size()) {
                                        //Show
                                        Intent intent = new Intent(getApplicationContext(), simulado5Resultcaveira.class);
                                        intent.putExtra("COUNT", count);
                                        intent.putExtra("RIGHT_ANSWER_COUNT", correct);
                                        Map<String, Integer> quantidadeQuestoesPorDisciplina = new HashMap<>();
                                        for (Question question : questionsDisplayed) {
                                            String disciplina = question.getDisciplina();

                                            if (quantidadeQuestoesPorDisciplina.containsKey(disciplina)) {
                                                int quantidadeAtual = quantidadeQuestoesPorDisciplina.get(disciplina);
                                                quantidadeQuestoesPorDisciplina.put(disciplina, quantidadeAtual + 1);
                                            } else {
                                                quantidadeQuestoesPorDisciplina.put(disciplina, 1);
                                            }
                                        }

                                        intent.putExtra("QUANTIDADE_QUESTOES_DISCIPLINA", (Serializable) quantidadeQuestoesPorDisciplina);

                                        startActivity(intent);
                                        finish();
                                        overridePendingTransition(R.anim.entrando, R.anim.saindo);

                                    }  else {
                                        quizCount++;
                                        position++;
                                        updateQuestion();
                                    }

                                }
                            }, 0);
                        }
                    });



                } else {
                    mAuth = FirebaseAuth.getInstance();
                    usersRef = FirebaseDatabase.getInstance().getReference("users");

                    FirebaseUser currentUser = mAuth.getCurrentUser();
                    if (currentUser != null) {
                        String userId = currentUser.getUid();
                        String disciplinaNome = questions.get(randomIndex).getDisciplina();
                        DatabaseReference disciplinaRef = usersRef.child(userId).child("disciplinas").child(disciplinaNome);
                        disciplinaRef.addListenerForSingleValueEvent(new ValueEventListener() {
                            @Override
                            public void onDataChange(@NonNull DataSnapshot dataSnapshot) {
                                if (dataSnapshot.exists()) {
                                    DisciplinaInfo disciplinaInfo = dataSnapshot.getValue(DisciplinaInfo.class);
                                    if (disciplinaInfo != null) {
                                        int erros = disciplinaInfo.getErros() + 1;
                                        int resolvidas = disciplinaInfo.getResolvidas() + 1;
                                        disciplinaRef.child("erros").setValue(erros);
                                        disciplinaRef.child("resolvidas").setValue(resolvidas);
                                    }
                                }
                            }


                            @Override
                            public void onCancelled(@NonNull DatabaseError databaseError) {
                                // Ocorreu um erro ao acessar o banco de dados
                            }
                        });
                    }
                    // answer is wrong..
                    wrong++;
                    b3.setBackgroundColor(Color.RED);

                    if (b1.getText().toString().equals(Rightanswer)) {
                        b1.setBackgroundColor(Color.GREEN);
                        b1.setEnabled(false);
                        b2.setEnabled(false);
                        b3.setEnabled(false);
                        b4.setEnabled(false);
                        resolucao.setVisibility(View.VISIBLE);
                        bt.setVisibility(View.VISIBLE);
                    } else if (b2.getText().toString().equals(Rightanswer)) {
                        b2.setBackgroundColor(Color.GREEN);
                        b1.setEnabled(false);
                        b2.setEnabled(false);
                        b3.setEnabled(false);
                        b4.setEnabled(false);
                        bt.setVisibility(View.VISIBLE);
                        resolucao.setVisibility(View.VISIBLE);
                    } else if (b4.getText().toString().equals(Rightanswer)) {
                        b4.setBackgroundColor(Color.GREEN);
                        b1.setEnabled(false);
                        b2.setEnabled(false);
                        b3.setEnabled(false);
                        b4.setEnabled(false);
                        bt.setVisibility(View.VISIBLE);
                        resolucao.setVisibility(View.VISIBLE);

                    }

                    bt.setOnClickListener(new View.OnClickListener() {
                        @Override
                        public void onClick(View view) {
                            Handler handler = new Handler();
                            handler.postDelayed(new Runnable() {
                                @Override
                                public void run() {

                                    b1.setBackgroundColor(Color.parseColor("#444444"));
                                    b2.setBackgroundColor(Color.parseColor("#444444"));
                                    b3.setBackgroundColor(Color.parseColor("#444444"));
                                    b4.setBackgroundColor(Color.parseColor("#444444"));
                                    b1.setEnabled(true);
                                    b2.setEnabled(true);
                                    b3.setEnabled(true);
                                    b4.setEnabled(true);
                                    resolucao.setVisibility(View.INVISIBLE);
                                    bt.setVisibility(View.INVISIBLE);

                                    overridePendingTransition(R.anim.entrando, R.anim.saindo);
                                    if (questionsDisplayed.size() == questions.size()) {
                                        //Show
                                        Intent intent = new Intent(getApplicationContext(), simulado5Resultcaveira.class);
                                        intent.putExtra("COUNT", count);
                                        intent.putExtra("RIGHT_ANSWER_COUNT", correct);
                                        Map<String, Integer> quantidadeQuestoesPorDisciplina = new HashMap<>();
                                        for (Question question : questionsDisplayed) {
                                            String disciplina = question.getDisciplina();

                                            if (quantidadeQuestoesPorDisciplina.containsKey(disciplina)) {
                                                int quantidadeAtual = quantidadeQuestoesPorDisciplina.get(disciplina);
                                                quantidadeQuestoesPorDisciplina.put(disciplina, quantidadeAtual + 1);
                                            } else {
                                                quantidadeQuestoesPorDisciplina.put(disciplina, 1);
                                            }
                                        }

                                        intent.putExtra("QUANTIDADE_QUESTOES_DISCIPLINA", (Serializable) quantidadeQuestoesPorDisciplina);

                                        startActivity(intent);
                                        finish();
                                        overridePendingTransition(R.anim.entrando, R.anim.saindo);

                                    }  else {
                                        quizCount++;
                                        position++;
                                        updateQuestion();
                                    }

                                }
                            }, 0);
                        }
                    });


                }

            }
        });

        b4.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View view) {
                if (b4.getText().toString().equals(Rightanswer)) {
                    b4.setBackgroundColor(Color.GREEN);
                    mAuth = FirebaseAuth.getInstance();
                    usersRef = FirebaseDatabase.getInstance().getReference("users");

                    FirebaseUser currentUser = mAuth.getCurrentUser();
                    if (currentUser != null) {
                        String userId = currentUser.getUid();
                        String disciplinaNome = questions.get(randomIndex).getDisciplina();
                        DatabaseReference disciplinaRef = usersRef.child(userId).child("disciplinas").child(disciplinaNome);
                        disciplinaRef.addListenerForSingleValueEvent(new ValueEventListener() {
                            @Override
                            public void onDataChange(@NonNull DataSnapshot dataSnapshot) {
                                if (dataSnapshot.exists()) {
                                    DisciplinaInfo disciplinaInfo = dataSnapshot.getValue(DisciplinaInfo.class);
                                    if (disciplinaInfo != null) {
                                        int acertos = disciplinaInfo.getAcertos() + 1;
                                        int resolvidas = disciplinaInfo.getResolvidas() + 1;
                                        disciplinaRef.child("acertos").setValue(acertos);
                                        disciplinaRef.child("resolvidas").setValue(resolvidas);
                                    }
                                }
                            }


                            @Override
                            public void onCancelled(@NonNull DatabaseError databaseError) {
                                // Ocorreu um erro ao acessar o banco de dados
                            }
                        });
                    }
                    correct++;
                    b1.setEnabled(false);
                    b2.setEnabled(false);
                    b3.setEnabled(false);
                    b4.setEnabled(false);
                    bt.setVisibility(View.VISIBLE);
                    resolucao.setVisibility(View.VISIBLE);


                    bt.setOnClickListener(new View.OnClickListener() {
                        @Override
                        public void onClick(View view) {
                            Handler handler = new Handler();
                            handler.postDelayed(new Runnable() {
                                @Override
                                public void run() {

                                    b4.setBackgroundColor(Color.parseColor("#444444"));
                                    b1.setEnabled(true);
                                    b2.setEnabled(true);
                                    b3.setEnabled(true);
                                    b4.setEnabled(true);
                                    resolucao.setVisibility(View.INVISIBLE);
                                    bt.setVisibility(View.INVISIBLE);

                                    overridePendingTransition(R.anim.entrando, R.anim.saindo);
                                    if (questionsDisplayed.size() == questions.size()) {
                                        //Show
                                        Intent intent = new Intent(getApplicationContext(), simulado5Resultcaveira.class);
                                        intent.putExtra("COUNT", count);
                                        intent.putExtra("RIGHT_ANSWER_COUNT", correct);
                                        Map<String, Integer> quantidadeQuestoesPorDisciplina = new HashMap<>();
                                        for (Question question : questionsDisplayed) {
                                            String disciplina = question.getDisciplina();

                                            if (quantidadeQuestoesPorDisciplina.containsKey(disciplina)) {
                                                int quantidadeAtual = quantidadeQuestoesPorDisciplina.get(disciplina);
                                                quantidadeQuestoesPorDisciplina.put(disciplina, quantidadeAtual + 1);
                                            } else {
                                                quantidadeQuestoesPorDisciplina.put(disciplina, 1);
                                            }
                                        }

                                        intent.putExtra("QUANTIDADE_QUESTOES_DISCIPLINA", (Serializable) quantidadeQuestoesPorDisciplina);

                                        startActivity(intent);
                                        finish();
                                        overridePendingTransition(R.anim.entrando, R.anim.saindo);

                                    }  else {
                                        quizCount++;
                                        position++;
                                        updateQuestion();
                                    }

                                }
                            }, 0);
                        }
                    });



                } else {

                    // answer is wrong..
                    mAuth = FirebaseAuth.getInstance();
                    usersRef = FirebaseDatabase.getInstance().getReference("users");

                    FirebaseUser currentUser = mAuth.getCurrentUser();
                    if (currentUser != null) {
                        String userId = currentUser.getUid();
                        String disciplinaNome = questions.get(randomIndex).getDisciplina();
                        DatabaseReference disciplinaRef = usersRef.child(userId).child("disciplinas").child(disciplinaNome);
                        disciplinaRef.addListenerForSingleValueEvent(new ValueEventListener() {
                            @Override
                            public void onDataChange(@NonNull DataSnapshot dataSnapshot) {
                                if (dataSnapshot.exists()) {
                                    DisciplinaInfo disciplinaInfo = dataSnapshot.getValue(DisciplinaInfo.class);
                                    if (disciplinaInfo != null) {
                                        int erros = disciplinaInfo.getErros() + 1;
                                        int resolvidas = disciplinaInfo.getResolvidas() + 1;
                                        disciplinaRef.child("erros").setValue(erros);
                                        disciplinaRef.child("resolvidas").setValue(resolvidas);
                                    }
                                }
                            }


                            @Override
                            public void onCancelled(@NonNull DatabaseError databaseError) {
                                // Ocorreu um erro ao acessar o banco de dados
                            }
                        });
                    }
                    wrong++;
                    b4.setBackgroundColor(Color.RED);

                    if (b1.getText().toString().equals(Rightanswer)) {
                        b1.setBackgroundColor(Color.GREEN);
                        b1.setEnabled(false);
                        b2.setEnabled(false);
                        b3.setEnabled(false);
                        b4.setEnabled(false);
                        resolucao.setVisibility(View.VISIBLE);
                        bt.setVisibility(View.VISIBLE);
                    } else if (b2.getText().toString().equals(Rightanswer)) {
                        b2.setBackgroundColor(Color.GREEN);
                        b1.setEnabled(false);
                        b2.setEnabled(false);
                        b3.setEnabled(false);
                        b4.setEnabled(false);
                        bt.setVisibility(View.VISIBLE);
                        resolucao.setVisibility(View.VISIBLE);
                    } else if (b3.getText().toString().equals(Rightanswer)) {
                        b3.setBackgroundColor(Color.GREEN);
                        b1.setEnabled(false);
                        b2.setEnabled(false);
                        b3.setEnabled(false);
                        b4.setEnabled(false);
                        bt.setVisibility(View.VISIBLE);
                        resolucao.setVisibility(View.VISIBLE);

                    }

                    bt.setOnClickListener(new View.OnClickListener() {
                        @Override
                        public void onClick(View view) {
                            Handler handler = new Handler();
                            handler.postDelayed(new Runnable() {
                                @Override
                                public void run() {

                                    b1.setBackgroundColor(Color.parseColor("#444444"));
                                    b2.setBackgroundColor(Color.parseColor("#444444"));
                                    b3.setBackgroundColor(Color.parseColor("#444444"));
                                    b4.setBackgroundColor(Color.parseColor("#444444"));
                                    b1.setEnabled(true);
                                    b2.setEnabled(true);
                                    b3.setEnabled(true);
                                    b4.setEnabled(true);
                                    resolucao.setVisibility(View.INVISIBLE);
                                    bt.setVisibility(View.INVISIBLE);

                                    overridePendingTransition(R.anim.entrando, R.anim.saindo);

                                    if (questionsDisplayed.size() == questions.size()) {
                                        //Show
                                        Intent intent = new Intent(getApplicationContext(), simulado5Resultcaveira.class);
                                        intent.putExtra("COUNT", count);
                                        intent.putExtra("RIGHT_ANSWER_COUNT", correct);
                                        Map<String, Integer> quantidadeQuestoesPorDisciplina = new HashMap<>();
                                        for (Question question : questionsDisplayed) {
                                            String disciplina = question.getDisciplina();

                                            if (quantidadeQuestoesPorDisciplina.containsKey(disciplina)) {
                                                int quantidadeAtual = quantidadeQuestoesPorDisciplina.get(disciplina);
                                                quantidadeQuestoesPorDisciplina.put(disciplina, quantidadeAtual + 1);
                                            } else {
                                                quantidadeQuestoesPorDisciplina.put(disciplina, 1);
                                            }
                                        }

                                        intent.putExtra("QUANTIDADE_QUESTOES_DISCIPLINA", (Serializable) quantidadeQuestoesPorDisciplina);

                                        startActivity(intent);
                                        finish();
                                        overridePendingTransition(R.anim.entrando, R.anim.saindo);

                                    }  else {
                                        quizCount++;
                                        position++;
                                        updateQuestion();
                                    }

                                }
                            }, 0);
                        }
                    });


                }

            }
        });

    }

    @Override
    protected void onStart() {
        super.onStart();
        reference.addValueEventListener(valueEventListener);
    }
    @Override
    protected void onStop() {
        super.onStop();
        reference.removeEventListener(valueEventListener);
    }


    @Override
    public boolean onCreateOptionsMenu(Menu menu) {
        // Inflate the menu; this adds items to the action bar if it is present.
        getMenuInflater().inflate(R.menu.menu_brothers, menu);




        return true;
    }




    @Override
    public boolean onOptionsItemSelected(final MenuItem item) {
        // Handle action bar item clicks here. The action bar will
        // automatically handle clicks on the Home/Up button, so long
        // as you specify a parent activity in AndroidManifest.xml.
        int id = item.getItemId();

        //noinspection SimplifiableIfStatement
        if (id == R.id.coments) {
            showCommentsDialog();

        }
        if (id == R.id.proxima) {

            position++;

            if (questionsDisplayed.size() == questions.size()) {
                //Show
                Intent intent = new Intent(getApplicationContext(), simulado5Resultcaveira.class);
                intent.putExtra("COUNT", count);
                intent.putExtra("RIGHT_ANSWER_COUNT", correct);
                Map<String, Integer> quantidadeQuestoesPorDisciplina = new HashMap<>();
                for (Question question : questionsDisplayed) {
                    String disciplina = question.getDisciplina();

                    if (quantidadeQuestoesPorDisciplina.containsKey(disciplina)) {
                        int quantidadeAtual = quantidadeQuestoesPorDisciplina.get(disciplina);
                        quantidadeQuestoesPorDisciplina.put(disciplina, quantidadeAtual + 1);
                    } else {
                        quantidadeQuestoesPorDisciplina.put(disciplina, 1);
                    }
                }

                intent.putExtra("QUANTIDADE_QUESTOES_DISCIPLINA", (Serializable) quantidadeQuestoesPorDisciplina);

                startActivity(intent);
                finish();
                overridePendingTransition(R.anim.entrando, R.anim.saindo);

            }  else {
                quizCount++;
                updateQuestion();
            }

            b1.setBackgroundColor(Color.parseColor("#444444"));
            b2.setBackgroundColor(Color.parseColor("#444444"));
            b3.setBackgroundColor(Color.parseColor("#444444"));
            b4.setBackgroundColor(Color.parseColor("#444444"));
            b1.setEnabled(true);
            b2.setEnabled(true);
            b3.setEnabled(true);
            b4.setEnabled(true);
            resolucao.setVisibility(View.INVISIBLE);
            bt.setVisibility(View.INVISIBLE);


        }


        if (id == R.id.btnvolta) {
            if (position> 0) {
                position--;

                currentQuestion = questionsDisplayed.get(position);
                updateQuestion();
            }


            b1.setBackgroundColor(Color.parseColor("#444444"));
            b2.setBackgroundColor(Color.parseColor("#444444"));
            b3.setBackgroundColor(Color.parseColor("#444444"));
            b4.setBackgroundColor(Color.parseColor("#444444"));
            b1.setEnabled(true);
            b2.setEnabled(true);
            b3.setEnabled(true);
            b4.setEnabled(true);
            resolucao.setVisibility(View.INVISIBLE);
            bt.setVisibility(View.INVISIBLE);



        }
        return super.onOptionsItemSelected(item);
    }

    private void showCommentsDialog() {
        Dialog dialog = new Dialog(this, R.style.DialogSlideAnim);
        dialog.setContentView(R.layout.dialog_comments);

        Button sendButton = dialog.findViewById(R.id.sendButton);
        EditText commentEditText = dialog.findViewById(R.id.commentEditText);
        // Obter o contêiner onde os comentários serão exibidos
        ViewGroup commentsContainer = dialog.findViewById(R.id.commentsLinearLayout);

        // Dentro do método onCreate da sua atividade
        TextView questionTitleTextView = dialog.findViewById(R.id.comentario);
        if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.N) {
            questionTitleTextView.setText(Html.fromHtml(questions.get(randomIndex).getQuestion(), Html.FROM_HTML_MODE_COMPACT));
        }

        TextView respostaquestion = dialog.findViewById(R.id.resposta);
        if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.N) {
            respostaquestion.setText(Html.fromHtml("<b>Resposta:</b> "+questions.get(randomIndex).getAnswer(), Html.FROM_HTML_MODE_COMPACT));
        }

        TextView coments = dialog.findViewById(R.id.coments);
        coments.setText(""+ questions.get(randomIndex).getResolucao());





        dialog.show();
    }


    private Object getCurrentTimestamp() {

        SimpleDateFormat sdf = new SimpleDateFormat("dd/MM/yyyy HH:mm", Locale.getDefault());
        return sdf.format(new Date());
    }



    @Override
    public void onBackPressed() {
        super.onBackPressed();
        overridePendingTransition(R.anim.entrando_principal, R.anim.siando_principal);

    }


}


